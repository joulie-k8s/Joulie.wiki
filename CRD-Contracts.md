# CRD contracts

The two custom resources through which Joulie's components talk, `NodeHardware` and `NodeTwin` (group `joulie.io/v1alpha1`, both cluster-scoped), field by field: who writes each field, what it means, and how the agent resolves what the controller manager writes. The Go types in `api/v1alpha1` (`nodehardware_types.go`, `nodetwin_types.go`) are the source of truth; `config/crd/bases/joulie.io_nodehardwares.yaml` and `config/crd/bases/joulie.io_nodetwins.yaml` are generated from them. The website's [CRD and Policy Model](https://joulie-k8s.github.io/Joulie/main/docs/architecture/policy/) page is the summary for users. Code references name the symbol first, then its file (see [Home](Home) for which code).

## Ownership per field

`NodeTwin` is written by two components, so ownership is defined per field. Every write carries a field manager, `FieldManagerControllerManager` (`joulie-controller-manager`) or `FieldManagerAgent` (`joulie-agent`) in `pkg/api/types.go`, so `kubectl get nodetwin <node> -o yaml --show-managed-fields` shows the owner of each field, and contract tests assert that no writer touches another owner's fields.

| Object | Field | Owner | Meaning |
|---|---|---|---|
| `NodeHardware` | `spec.nodeName` | Agent | which node this describes |
| `NodeHardware` | `status.*` | Agent | discovered hardware facts |
| `NodeHardware` | `status.cpu.governor`, `status.gpu.governor` | Agent | governor state read without writing, the presets the node accepts, and the baseline the agent restores |
| `NodeHardware` | `status.cpu.landmarks` | Agent | minimum, nominal and maximum boost frequency from cpufreq |
| `NodeHardware` | `status.gpu.powerDomains` | Agent | the GPUs that hold a power limit of their own, published only when fewer than `status.gpu.count`; readers use the count when it is absent |
| `NodeTwin` | `spec.*` | Controller manager (policy) | desired profile, caps, policy name, draining |
| `NodeTwin` | `spec.cpu.governor`, `spec.gpu.governor` | Controller manager (policy) | governor presets; absent means the agent leaves the governor as it is |
| `NodeTwin` | `status.controlStatus.*` | Agent | what was applied on the node, per component; the twin reads `gpu.result` to count only a GPU cap that applied |
| `NodeTwin` | `status.controlStatus.cpuGovernor`, `status.controlStatus.gpuGovernor` | Agent | outcome of the last governor write, with the native setting in `applied` |
| `NodeTwin` | `status.conditions` | Controller manager (twin) | `AgentReporting`: whether an agent publishes the node's `NodeHardware`, so whether anything enforces the caps in `spec` |
| `NodeTwin` | every other `status` field | Controller manager (twin) | the twin's computed state: measured power, headroom, stress scores, PUE |

Rules that follow from the table:

- The controller manager never writes `status.controlStatus`, and the agent never writes anything outside it. Both are patch-shaped so a violation is visible in the payload, not only in the result.
- Both components derive the object name from the node name with the same function (`ObjectNameForNode`, `pkg/api/types.go`), so a node whose name is not a valid object name still maps to one object.
- Writers skip a write when nothing changed. A write bumps `resourceVersion` and wakes every watcher, so idle nodes must not generate traffic. Unchanged state is rewritten at most every five minutes, which bounds how long a lost object stays unrepaired.
- `status` holds the twin's current computed state, forecasts included. That is what a twin is; the CRD field descriptions say so.

## NodeTwin spec

`NodeTwin` is the controller-manager-to-agent contract for one node. The `spec` carries desired state; the `status` carries twin output, control feedback and the schedulable class.

| Field | Required | Meaning |
|---|---|---|
| `spec.nodeName` | yes | the node |
| `spec.profile` | yes | `performance` or `eco` |
| `spec.cpu.packagePowerCapWatts` | no | absolute CPU package cap |
| `spec.cpu.packagePowerCapPctOfMax` | no | normalized CPU cap intent |
| `spec.cpu.governor.preset`, `.boost` | no | CPU governor preset (`performance`, `balanced`, `efficiency`) and boost (`on`, `off`) |
| `spec.gpu.powerCap.scope` | no | `perGpu` |
| `spec.gpu.powerCap.capWattsPerGpu` | no | absolute cap per GPU |
| `spec.gpu.powerCap.capPctOfMax` | no | percentage of the GPU's maximum power |
| `spec.gpu.governor.preset`, `.computeClockCeilingPctOfMax` | no | GPU governor preset (`auto`, `sustained`, `efficient`, `low`, `peak`) and, only with `efficient`, the compute clock ceiling |
| `spec.policy.name` | no | provenance and debugging |

Precedence in the agent:

1. CPU: `packagePowerCapWatts` if present, otherwise `packagePowerCapPctOfMax`.
2. GPU: `capWattsPerGpu` if present, otherwise `capPctOfMax`.

What the controller manager writes:

- CPU intent is commonly emitted as `packagePowerCapPctOfMax` on CPU-only nodes (`CPU_WRITE_ABSOLUTE_CAPS=false`); with `CPU_WRITE_ABSOLUTE_CAPS=true` it writes watts.
- A GPU node's CPU gets `packagePowerCapWatts` at `PERFORMANCE_CAP_WATTS` whatever the node's profile: capping the CPU of a GPU node slows the GPU data feed by more than it saves, so a GPU node gets only GPU caps.
- With `CPU_ECO_CAP_ON_UNCAPPABLE_GPU_NODES=true`, a GPU node whose `NodeHardware` reports GPUs without control (`status.gpu.controlAvailable` false: Intel GPUs, NVIDIA boards whose power limits read `[N/A]`) gets the CPU caps of its profile instead, as a CPU-only node does, so it does not run uncapped in eco. A node with no `NodeHardware` keeps the GPU node rule.
- GPU intent is `capPctOfMax` alone when the agent is expected to resolve the percentage to watts from device limits (`GPU_WRITE_ABSOLUTE_CAPS=false`), or `capWattsPerGpu` plus `capPctOfMax` when the controller manager has a model-based mapping (`GPU_MODEL_CAPS_JSON`, matched on the labels of `GPU_PRODUCT_LABEL_KEYS`) and `GPU_WRITE_ABSOLUTE_CAPS=true`. This is why a GPU node's spec may hold both.

Example, a GPU node in eco:

```yaml
apiVersion: joulie.io/v1alpha1
kind: NodeTwin
metadata:
  name: kwok-gpu-nvidia-0
spec:
  nodeName: kwok-gpu-nvidia-0
  profile: eco
  cpu:
    packagePowerCapWatts: 5000
  gpu:
    powerCap:
      scope: perGpu
      capPctOfMax: 60
      capWattsPerGpu: 240
  policy:
    name: static-partition-v1
```

The CPU of this GPU node is left at the performance cap; a CPU-only eco node would get `packagePowerCapPctOfMax: 60` instead. The GPU cap is both a percentage and the resolved watts per GPU, and the agent applies the watts.

## NodeTwin status: conditions and schedulable class

Besides the twin's numbers ([Digital twin model](Digital-Twin-Model)), the controller manager writes:

- `status.conditions`: the condition `AgentReporting` is `True` (reason `NodeHardwareCurrent`) while an agent publishes the node's `NodeHardware`, and `False` when none has (`NoNodeHardware`) or its last write is more than 15 minutes old (`NodeHardwareStale`), set in `cmd/controller-manager/twinstate.go`. The policy plans a managed node either way; `False` says the caps in `spec` are not enforced. `kubectl get nodetwins` shows it in the `Agent` column.
- `status.schedulableClass`: `performance`, `eco`, or `draining`, the transition safeguard active while a node moves toward eco with performance pods still on it. It is internal to the controller manager and the scheduler extender; users state placement intent only with the `joulie.io/workload-class` pod annotation. The node label `joulie.io/power-profile` (`performance` or `eco`) is the scheduler-facing supply signal.

## Governor fields

Only `pkg/governor` turns a preset into a native setting; every other component speaks presets, listed in `pkg/api/governor.go`. [Governors](Governors) gives the native setting of each preset.

| Field | Type | Owner | Description |
|---|---|---|---|
| `spec.cpu.governor.preset` | `performance`, `balanced`, `efficiency` | Controller manager | the CPU governor of every cpufreq policy: highest frequency at any load, demand-driven with a quick ramp, or demand-driven with an energy bias |
| `spec.cpu.governor.boost` | `on`, `off`, optional | Controller manager | frequency boost (turbo); absent leaves it as it is |
| `spec.gpu.governor.preset` | `auto`, `sustained`, `efficient`, `low`, `peak` | Controller manager | the GPU clock governor of every GPU: vendor default, data-path clocks held at their maximum with idle gating kept, compute clock under a ceiling, every clock at its minimum, every clock at its maximum with idle gating off |
| `spec.gpu.governor.computeClockCeilingPctOfMax` | number in (0, 100] | Controller manager | the compute clock ceiling of `efficient`, in percent of the maximum compute clock |
| `status.controlStatus.cpuGovernor`, `status.controlStatus.gpuGovernor` | `ControlResult` | Agent | outcome of the last governor write: `backend` (`cpufreq`, `amdgpu-sysfs`, `nvidia-smi`, or `none` or `http` when nothing is written), `result`, `message`, and `applied`, the native setting in effect |
| `NodeHardware.status.cpu.governor` | object | Agent | `driver`, `driverMode`, `current`, `available`, `epp`, `boost` (`state` `on` or `off`; `scope` `global` for `cpufreq/boost`, `per-cpu` for each policy's `boost`, `no-turbo` for the inverted `intel_pstate/no_turbo`), `presets` (each with the result it gives, `applied` or `equivalent`), `baseline`, `writable` |
| `NodeHardware.status.gpu.governor` | object | Agent | `mechanism`, `current`, `presets`, `clockRangesMHz` (`graphics`, `memory`, `fabric`), `baseline` (per GPU, keyed by PCI bus id), `writable`, `uniform` |

A preset a node cannot express is left out of its `presets`. Beside the governor block the agent publishes the cpufreq frequency landmarks in `NodeHardware.status.cpu.landmarks` (`minFreqMHz`, `nominalFreqMHz`, `maxBoostMHz`).

`kubectl get nodetwins` shows the presets in the columns `CPU-Gov` and `GPU-Gov`; an empty column means no preset, so the agent changes nothing there, or puts back its baseline if it changed something.

The result values are `applied`, `applied-unverified`, `equivalent`, `unsupported`, `not-applied`, `refused`, `drift`, `contended`, `disabled`, `restored` and `error` ([Agent control](Agent-Control#governor-control) says when each occurs). `ControlResult` is shared with the cap results, so the CRD does not enumerate them.

The twin and the scheduler extender read no governor field: a governor moves the measured power, which the twin reads.

## Governor policy rules

A governor decides how eagerly a CPU or GPU raises its clocks. It saves less than a cap and slows work less. Joulie sets one vendor-neutral preset per component, which the agent maps to the node's native settings. The preset follows the profile the node runs at, so a draining node keeps the performance presets, as it keeps the performance caps. Pod classes (`joulie.io/workload-class`) only steer placement. The controller manager computes the presets in `governorIntents` (`cmd/controller-manager/governor_config.go`).

Off by default: the controller manager writes presets only with `GOVERNOR_CONTROL` set to `cpu`, `gpu` or `all`, and the agent applies them only with `GOVERNOR_WRITES=true`.

| Node state | CPU-only node: `spec.cpu.governor` | GPU node: `spec.cpu.governor` | `spec.gpu.governor` | Why |
|---|---|---|---|---|
| ActivePerformance | `CPU_GOVERNOR_PERFORMANCE_PRESET` (`performance`), boost left alone | not written (`CPU_GOVERNOR_ON_GPU_NODES=false`) | the model's entry in `GPU_GOVERNOR_MODEL_PRESETS_JSON`, else `GPU_GOVERNOR_PERFORMANCE_PRESET` (empty: not written) | race to idle; a data path is held only on models the operator opted in |
| DrainingPerformance | as ActivePerformance | not written | as ActivePerformance | performance pods still run |
| ActiveEco | `CPU_GOVERNOR_ECO_PRESET` (`efficiency`), with `CPU_GOVERNOR_ECO_BOOST` when set | not written | the model's entry, else `GPU_GOVERNOR_ECO_PRESET` (`efficient`, ceiling `GPU_GOVERNOR_ECO_CEILING_PCT_OF_MAX`, 80) | a compute-bound job's energy optimum sits below the maximum clock; a memory-bound one loses almost nothing |
| preset not in the node's `NodeHardware` presets | not written, one warning | | not written, one warning (no fallback to `auto`, which would override an operator's own setting) | never ask a node for what it cannot do |
| `GOVERNOR_CONTROL=off` | nothing written | nothing | nothing | the default |

- `GOVERNOR_CONTROL=cpu` writes only the CPU presets, `gpu` only the GPU ones. Any value other than `off`, `cpu`, `gpu` or `all` logs a warning and means `off`.
- A node gets only a preset its agent lists in `NodeHardware` `status.cpu.governor.presets` or `status.gpu.governor.presets`. Nothing replaces a preset the node does not list, so a setting the node's operator chose stays. A node whose agent finds no governor lists no preset and gets none.
- A `gpu.governor` block that holds a `baseline` and no `mechanism` is a discovery gap: the agent's GPU discovery did not answer and it had no earlier block to keep. The block lists no presets, and the configured GPU preset is still written, since dropping it would make the agent restore the baseline and set the preset again a reconcile later.
- `GPU_GOVERNOR_MODEL_PRESETS_JSON` sets the GPU presets and the ceiling per GPU model. Its keys are matched against the node's GPU product label value (the first of `GPU_PRODUCT_LABEL_KEYS` the node carries), as in `GPU_MODEL_CAPS_JSON`, and against the model the agent reports. It is how a model is opted in to `sustained`, which no default selects.
- An empty GPU preset, in a variable or a model entry, writes none. A preset or ceiling the controller manager cannot use logs a warning and keeps the default.
- With `GPU_GOVERNOR_SUSTAINED_ONLY_MULTI_GPU=true`, a node whose GPU preset is `sustained` gets it only while a running pod on it requests 2 or more GPUs, and no GPU governor otherwise, so its agent restores the baseline: held data paths cost idle power and pay off in transfers between GPUs. A pod's GPUs are the units of every GPU resource (`GPUResourceKind`, `pkg/api`: whole GPUs, MIG devices, partitions, shared replicas), from its requests, else its limits; pending, finished and terminating pods do not count. The rule is checked at every reconcile, so the preset follows such a pod within one `RECONCILE_INTERVAL`.
- When a field leaves the spec, because control was turned off or the node stopped listing the preset, the agent puts back the state it recorded before its first write.

### Status of the eco defaults

Both eco defaults are provisional: the [governor exploration](https://joulie-k8s.github.io/Joulie/main/docs/experiments/governor-exploration/) has run in the simulator only: its sweep on emulated nodes (Tier A), the sensitivity of its conclusions to the assumed parameters (Q5) and the functional checks on the simulated cluster (Tier B); its rule also needs energy measured on the simulated cluster and the assumed parameters measured on hardware. In that sweep, judged per profile, GPU `efficient` at 80 % lowers energy by 11 to 17 % with a p95 slowdown of 17.1 to 17.6 % on every GPU model that can express it, within the eco limit of 20 % at every value of the assumed parameters the sweep varies; the models agree because they share the assumed clock parameters ([Governors](Governors) gives those parameters). CPU `efficiency` passes Tier A on 2 of the 5 CPU drivers, with a worst cell over 20 % on both, and Q5 on 1, so as a default for every driver it does not pass; at the frequency ramp the profiles assume, it also lengthens a compute-bound burst by 71 to 127 %. Both are decided again on measured data in [#116](https://github.com/joulie-k8s/Joulie/issues/116).

## NodeHardware

`NodeHardware` is the agent-to-controller-manager contract for discovered node capabilities. It is status-oriented and agent-owned; users do not normally create it.

| Field | Meaning |
|---|---|
| `spec.nodeName` | the node |
| `status.cpu` | raw model string; normalized inventory model when recognized; sockets, total cores, cores per socket; runtime CPU cap range when available; frequency landmarks (`landmarks`); the cpufreq governor state, the presets the node accepts and the baseline the agent restores (`governor`); control and telemetry availability |
| `status.gpu` | raw model string; normalized inventory model when recognized; GPU count; runtime GPU cap range when available (`capRangePerGpu`); the GPU clock governor state, clock ranges, the presets the GPUs accept and the baseline per GPU (`governor`); control and telemetry availability |
| `status.capabilities` | `cpuControl`, `gpuControl`, `cpuTelemetry`, `gpuTelemetry` |
| `status.quality` | overall discovery quality and warnings |

`status.quality.overall` is `exact` when the CPU model, and the GPU model when the node has GPUs, are recognized against the inventory; `heuristic` when a raw CPU or GPU model is present but not recognized; `unavailable` when no CPU or GPU model was found.

Example, for an 8x H100 NVL node on a 2x Xeon Platinum 8260 host, with the governor blocks abridged. The object is named after the node:

```yaml
apiVersion: joulie.io/v1alpha1
kind: NodeHardware
metadata:
  name: kwok-gpu-nvidia-0
spec:
  nodeName: kwok-gpu-nvidia-0
status:
  cpu:
    rawModel: Intel(R) Xeon(R) Platinum 8260 CPU @ 2.40GHz
    model: INTEL_XEON_PLATINUM_8260
    vendor: GenuineIntel
    sockets: 2
    totalCores: 96
    coresPerSocket: 48
    driverFamily: intel_pstate
    controlAvailable: true
    telemetryAvailable: true
    governor:
      driver: intel_pstate
      current: powersave
      presets:
      - {preset: performance, native: performance, result: applied}
      - {preset: balanced, native: powersave epp=balance_performance, result: applied}
      - {preset: efficiency, native: powersave epp=balance_power, result: applied}
      writable: true
  gpu:
    rawModel: NVIDIA H100 NVL
    model: NVIDIA_H100_NVL
    vendor: nvidia
    count: 8
    capRangePerGpu:
      minWatts: 200
      maxWatts: 400
    controlAvailable: true
    telemetryAvailable: true
    governor:
      mechanism: nvidia-smi
      presets:
      - {preset: auto, native: unknown, result: equivalent}
      - {preset: efficient, native: "-lgc 345,1425", result: applied}
      writable: true
  capabilities:
    cpuControl: true
    gpuControl: true
    cpuTelemetry: true
    gpuTelemetry: true
  quality:
    overall: exact
```

The controller manager uses `NodeHardware` as the source of truth for hardware recognition against the inventory, for the hardware family of each node that the per-family performance split reads ([Policy algorithms](Policy-Algorithms#performance-node-selection)), and for per-device fallback when only part of the node is recognized. In simulator-first setups it falls back to node hardware labels while `NodeHardware` has not been published yet, which keeps simulator examples lightweight with the same architecture once the agent publishes.

## Backend selection

Telemetry and control backends are chosen with environment variables on the agent, not through a CRD:

- `NodeTwin.spec` says what state a node should reach,
- `NodeHardware` says what the node is and what it can do,
- the agent's environment variables say how it observes and actuates that node.

The variables are `TELEMETRY_CPU_SOURCE`, `TELEMETRY_CPU_CONTROL` and `TELEMETRY_GPU_CONTROL`, each `host` (the default: real node interfaces), `http` or `none`. The code reads no `TELEMETRY_GPU_SOURCE`. For simulator and KWOK setups they are set to `http`, with the endpoint variables pointing at the simulator service (for example `http://joulie-telemetry-sim.joulie-sim-demo.svc.cluster.local`). Backend configuration carries no hardware identity: it only routes to host interfaces or to an HTTP endpoint, and is no substitute for `NodeHardware`. The runtime contract, the HTTP payloads and the result values are on [Telemetry inputs](Telemetry-Inputs).
