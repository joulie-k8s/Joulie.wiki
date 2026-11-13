# Digital twin model

What the controller manager's digital twin computes for each node and from which formulas: the measured power it starts from, the node TDP and capped budget, power headroom, PSU stress, and the health signals of the twin itself. Cooling stress and the estimated PUE are on [Cooling and PUE](Cooling-and-PUE). The twin is `Compute` in `pkg/controller/twin/twin.go`; the controller manager resolves its inputs in `cmd/controller-manager/twinstate.go` and `cmd/controller-manager/nodepower.go`. The website's [Digital Twin](https://joulie-k8s.github.io/Joulie/main/docs/architecture/digital-twin/) page is the summary for users. Code references name the symbol first, then its file (see [Home](Home) for which code).

The twin is a parametric model, O(1) per node, run on every reconcile; it does not simulate. Every power-derived score starts from one number, the measured node power `measuredNodePowerW`: the twin is not a cap-based estimator. It reads what the node draws and compares it against budgets it derives from hardware.

## Implementation

- `Input`: everything needed to compute twin state for one node (hardware, profile, cap percentages, measured power, power trend, facility and topology signals).
- `Output`: the computed `NodeTwin.status` fields.
- `Compute(Input) Output`: derives the TDP and capped budgets, then calls the helpers below.
- `computePowerHeadroom`, `computeCoolingStress`, `computePSUStress`: the three score formulas.

## PowerMeasurement

The `status.powerMeasurement` block carries the power data the scheduler extender scores with:

| Field | Unit | Description |
|---|---|---|
| `source` | string | where the power reading came from ([below](#the-measured-power)) |
| `measuredNodePowerW` | W | current power of the CPU packages plus the GPUs (`NODE_POWER_SCOPE=components`, the default) or of the whole host (`NODE_POWER_SCOPE=host`) |
| `cpuCappedPowerW` | W | CPU power budget: CPU TDP x cap percentage, clamped up to the bottom of the CPU cap range (min watts per socket x sockets), as the agent clamps the cap it applies |
| `gpuCappedPowerW` | W | GPU power budget (GPU TDP x cap percentage, or the GPU TDP where the cap does not apply) |
| `nodeCappedPowerW` | W | total node power budget (CPU plus GPU capped power) |
| `cpuTdpW` | W | CPU thermal design power (max watts per socket x sockets) |
| `gpuTdpW` | W | GPU thermal design power (max watts per GPU x GPU power domains, 0 when no GPU is present) |
| `nodeTdpW` | W | total node TDP (CPU plus GPU) |
| `powerTrendWPerMin` | W/min | rolling derivative of node power over a 5 minute window (`powerTrendWindow`, `cmd/controller-manager/twinstate.go`); positive is rising |

The scheduler adds the pod's marginal power to `measuredNodePowerW` to compute projected headroom against `nodeCappedPowerW`, and `powerTrendWPerMin` feeds its trend bonus ([Scheduler scoring](Scheduler-Scoring)).

## The measured power

The controller manager resolves `measuredNodePowerW` before calling the twin. `NODE_POWER_SOURCE` selects the source:

| `NODE_POWER_SOURCE` | Behaviour | `source` written |
|---|---|---|
| `prometheus` (chart default) | one grouped query per reconcile against `NODE_POWER_PROMETHEUS_ADDRESS` (default `PROMETHEUS_ADDRESS`), every node read from the answer. The default preset `otel` reads the OpenTelemetry metrics `hw.energy` (as a rate) and `hw.power` of the CPU packages and GPUs, keyed by `k8s.node.name`; `NODE_POWER_PRESET` selects Kepler or a custom query instead ([Telemetry inputs](Telemetry-Inputs)) | `prometheus`, or `prometheus-no-data` when there is no address, the query fails, or the answer has no positive reading for the node |
| `http` | GETs `NODE_POWER_HTTP_ENDPOINT` (with `{node}` substituted) and reads one OTLP JSON document with the same rules, such as the simulator's `/otlp/telemetry/{node}`. The legacy `packagePowerWatts` JSON is read until v0.4.0: its power is the first positive of `packagePowerWatts` and `cpu.packagePowerWatts`, whatever `NODE_POWER_SCOPE` says, and 0 W when neither is positive | `http`; `http-error` when the request fails or the answer is unreadable or over 8 MiB; `http-no-endpoint` |
| `static` (code default) | returns 0 W | `static` |

`NODE_POWER_SCOPE=components`, the default, is the CPU packages plus the GPUs: the same boundary as `nodeTdpW` (CPU TDP plus GPU TDP), so headroom and cooling stress compare like with like. `host` reads the whole host instead, which includes memory, fans and the platform and exceeds `nodeTdpW` under load.

Without the chart, the code default is `static`, and an unconfigured controller manager reports 0 W for every node: headroom reads 100 and cooling stress reads 0 everywhere, so the scores rank nothing until a source is configured.

`kepler` and `utilization` are reserved source values; no component writes them yet. When a reading exceeds twice the node's TDP the controller manager logs a one-shot warning, because that is the signature of a cumulative joules counter read as watts.

## Node TDP and the capped budget

Both power formulas need the node's hardware limits, derived from `NodeHardware.status`:

```text
cpuTdp  = cpuMaxWattsPerSocket x sockets
gpuTdp  = gpuMaxWatts x gpuPowerDomains   (0 when no GPU is present)
nodeTdp = cpuTdp + gpuTdp

cpuCappedPower  = max(cpuTdp x cpuCapPct / 100, cpuMinWattsPerSocket x sockets)
gpuCappedPower  = gpuTdp x gpuCapPct / 100   (gpuTdp where the GPU cap does not apply)
nodeCappedPower = cpuCappedPower + gpuCappedPower
```

- `cpuCapPct` and `gpuCapPct` come from the resolved `NodeTwin.spec` intent, defaulting to 100 when unset or not positive. The CPU budget is clamped up to the bottom of the CPU cap range, as the agent clamps the cap it applies ([Agent control](Agent-Control#cpu-cap)).
- `gpuPowerDomains` is the number of GPUs that hold a power limit of their own, `status.gpu.powerDomains`, and `status.gpu.count` when the agent publishes none, which it does whenever every counted GPU holds its own. On a two-die AMD package such as an MI250X both dies are counted GPUs, and only the primary holds a limit, which bounds the package: four MI250X are eight GPUs, four power domains of 560 W and a `gpuTdp` of 2240 W. The planned node power the rack PSU estimate adds up counts the GPU cap the same way.
- The GPU cap counts only where it applies. It does not when the agent's last GPU cap result, `status.controlStatus.gpu.result`, is `blocked` or `error`, or when `NodeHardware` reports GPUs without control (`status.gpu.controlAvailable` false: Intel GPUs without a default limit in sysfs, NVIDIA boards whose power limits read `[N/A]`) and that result is not `applied`; an `applied` result counts, since the simulator's HTTP backend caps GPUs the agent cannot list. The controller manager reads the result and never writes it. `effectiveCapState.gpuPct` keeps the planned percentage.
- When the socket count is unknown but a per-socket maximum is known, the twin assumes one socket. A zero socket count would multiply the per-socket maximum down to zero, and a zero budget reads as unlimited headroom, so a busy node would look like the emptiest one in the cluster. One socket underestimates the budget on a multi-socket machine, which is the safe direction: the node looks fuller than it is rather than infinitely free.

### Reference node

The examples on this page and on [Cooling and PUE](Cooling-and-PUE) use a node with two AMD EPYC 9654 sockets (360 W per socket at the top of the cap range, 320 W at the bottom, the catalog's cTDP low end, [Hardware catalog](Hardware-Catalog)) and four NVIDIA H100 NVL GPUs (400 W each), running eco at a 60 % cap on both CPU and GPU:

| Quantity | Value |
|---|---|
| `cpuTdpW` | 360 x 2 = 720 W |
| `gpuTdpW` | 400 x 4 = 1600 W |
| `nodeTdpW` | 2320 W |
| `cpuCappedPowerW` | max(720 x 0.6, 320 x 2) = max(432, 640) = 640 W: the agent cannot cap the CPU below its range |
| `gpuCappedPowerW` | 1600 x 0.6 = 960 W |
| `nodeCappedPowerW` | 1600 W |

## Power headroom

`computePowerHeadroom`, the fraction of the node's capped budget still unused:

```text
headroom = min(100, (nodeCappedPower - measuredPower) / nodeCappedPower x 100)
```

It is clamped at 100 at the top but not at the bottom: a node drawing more than its budget scores negative, which ranks it below an idle node instead of tying with one. If `nodeCappedPower` is 0 (unknown hardware) the score is 100, a neutral value that does not penalize nodes the twin knows nothing about. The result is `status.predictedPowerHeadroomScore`.

Examples on the reference node (1600 W budget): at a measured 1160 W, (1600 - 1160) / 1600 x 100 = 27.5; at 1800 W, over its eco budget, (1600 - 1800) / 1600 x 100 = -12.5.

The scheduler prefers its own projected headroom, computed from `powerMeasurement` plus the candidate pod's marginal watts, and falls back to `predictedPowerHeadroomScore` only for a node with no `powerMeasurement` block.

## PSU stress

`computePSUStress`, how close a rack is to its power supply limit:

```text
rackPower = rackTotalPowerW, or clusterTotalPowerW when no rack total is known
psuStress = clamp(rackPower / 50000 x 100, 0, 100)
```

| Term | Meaning |
|---|---|
| `rackTotalPowerW` | the power of the node's rack: the facility's rack power input (`FACILITY_RACK_POWER_QUERY`, keyed by the `joulie.io/rack` value) when it reads that rack, else the sum of the estimated power of every node with the same `joulie.io/rack` label. Set only when rack topology is available |
| `clusterTotalPowerW` | fallback: the total cluster IT power from the facility metrics poller, used when no rack total is known |
| `50000` W | the reference rack capacity, `referenceRackCapacityW` in `computePSUStress`; **assumed**, with no source; for scale, a 2024 survey puts the average typical rack at 8 kW [UPTIME-2024]. A real deployment would take it from per-rack facility data |

When neither power figure is available the score is 0. The cluster IT power comes from the facility metrics poller, which is disabled by default, so PSU stress is 0 on a default install without rack labels. Without rack topology every node reports the same cluster-wide score, on purpose: a PDU brownout affects every node behind it, not only the one drawing the most. Example: a rack drawing 30 kW scores 30000 / 50000 x 100 = 60.

The scheduler does not read the score. It is published as `status.predictedPsuStressScore` for observability and reserved for rack-topology-aware placement. It is not a model of PSU losses ([PSU efficiency](PSU-Efficiency)).

## What the scheduler and the policy read

Of the twin's outputs the scheduler extender reads `schedulableClass`, `predictedCoolingStressScore`, the whole `powerMeasurement` block, and `predictedPowerHeadroomScore` as a fallback; `predictedPsuStressScore` and `estimatedPUE` are not part of its score. It caches the `NodeTwin` objects (`CACHE_TTL`, 30 s), so a scheduling attempt costs one cache lookup per node. The twin reads no governor field: a governor moves the measured power, which the twin reads through `measuredNodePowerW`.

In the controller manager the twin's `schedulableClass` carries the transition guard: `draining` while a node moving from performance to eco still runs performance pods ([Policy algorithms](Policy-Algorithms#downgrade-guard)).

## Twin health

The controller manager exports the age and the input of each twin, for the chart's alerts `JoulieTwinStale` and `JoulieNodePowerNoData` (`cmd/controller-manager/twin_metrics.go`):

- `joulie_twin_status_updated_timestamp_seconds{node}` (`twinFreshness`) is the Unix time of the `NodeTwin` status last written for the node (`status.lastUpdated`). A node planned before any write holds the time of the reconcile that first planned it, so a twin the controller manager never manages to write ages as one it stopped writing. A node that leaves the plan loses its series. `time() - joulie_twin_status_updated_timestamp_seconds` is the age of the twin.
- `joulie_twin_nodes_power_source{source}` (`recordPowerSources`) counts managed nodes per `status.powerMeasurement.source` of the last reconcile. Every source is set on every reconcile, `0` included, so an alert works from the first reconcile; like `joulie_twin_nodes_agent_reporting` it has no `node` label, and the nodes are the `NodeTwin`s with that source.
- `joulie_twin_nodes_agent_reporting{status,reason}` counts managed nodes per `AgentReporting` condition ([CRD contracts](CRD-Contracts#nodetwin-status-conditions-and-schedulable-class)). All three series are set on every reconcile, `0` included, so `sum(joulie_twin_nodes_agent_reporting{status="false"}) > 0` works as an alert from the first reconcile; a node whose `NodeHardware` could not be read in a reconcile is not counted in it.
