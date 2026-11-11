# Scheduler scoring

How the scheduler extender filters and scores nodes for a pod: the inputs, the marginal power estimate, the score formula and the value of each of its constants, the fallbacks, and what it does not weigh. The extender is `cmd/scheduler/main.go` (`filterNodes`, `prioritizeNodes`, `scoreNode`), its power estimate `pkg/scheduler/powerest`. The website's [Scheduler Extender](https://joulie-k8s.github.io/Joulie/main/docs/architecture/scheduler/) page says how to deploy and configure it. Code references name the symbol first, then its file (see [Home](Home) for which code).

## Filter

One hard rule (`shouldFilterNode`): a pod with `joulie.io/workload-class: performance` is rejected from every node whose `NodeTwin.status.schedulableClass` is `eco` or `draining`. A label fallback also rejects nodes with `joulie.io/power-profile: eco` when no `NodeTwin` status is present. Standard pods (the default, or `joulie.io/workload-class: standard`) pass unconditionally, and nodes with no `NodeTwin` state are allowed for every class.

## Inputs per node

1. **Power measurement**, from `NodeTwin.status.powerMeasurement` ([Digital twin model](Digital-Twin-Model#powermeasurement)): `measuredNodePowerW`, the node's measured draw, the CPU packages plus the GPUs by default, read from Prometheus (OpenTelemetry `hw.*` metrics or Kepler) or an HTTP endpoint, or 0 with `NODE_POWER_SOURCE=static`; `nodeCappedPowerW`, the current budget (CPU plus GPU caps); `nodeTdpW`; `powerTrendWPerMin`.
2. **Twin scores**, from `NodeTwin.status`: `predictedPowerHeadroomScore` (the fallback headroom), `predictedCoolingStressScore` (0 cool, 100 at the cooling limit), `schedulableClass`.
3. **Pod demand**, from the pod's container specs: CPU cores requested, summed over containers; GPUs requested, from requests or else limits, each unit of every GPU resource weighted by the share of a GPU it stands for. A whole GPU (`nvidia.com/gpu`, `amd.com/gpu`, `gpu.intel.com/xe`) is 1; a MIG device (`nvidia.com/mig-<profile>`) is its compute slices out of 7, so `1g.12gb` is 1/7; an AMD partition (`amd.com/cpx_nps4`) is 1 over the partitions of its compute mode (SPX 1, DPX 2, TPX 3, QPX 4, CPX 8); a time-sliced or MPS replica (`nvidia.com/gpu.shared`) is the device it shares, since it can drive that device alone ([Shared and partitioned GPUs](https://joulie-k8s.github.io/Joulie/main/docs/hardware/gpus/#shared-and-partitioned-gpus)).
4. **Node hardware**, from `NodeHardware.status`: CPU model, total cores, max watts per socket; GPU model, count, max watts per GPU. Where `status.gpu.powerDomains` is below the count (the two dies of an MI250X), a counted GPU stands for `maxWatts x powerDomains / count`, the share of the limit that holds it.

The `NodeTwin` and `NodeHardware` objects come from an informer cache, and the scoring maps are rebuilt from it at most every `CACHE_TTL` (30 s), so a score never reads the API server.

## Marginal power estimation

Before scoring, the extender estimates how many watts this pod adds to each node (`EstimateMarginalImpact`, `pkg/scheduler/powerest/model.go`), which makes the score pod-specific: the same node scores differently for a 2-core pod and an 8-GPU training pod.

```text
podMarginalW = CPUUtilCoeff x (podCPUCores / nodeTotalCores) x nodeMaxCPUWatts
             + GPUUtilCoeff x (podGPUCount / nodeGPUCount)   x nodeMaxGPUWatts
```

The GPU coefficient differs by workload class, on the assumption that performance workloads drive GPUs harder. The defaults are in `DefaultCoefficients` (`pkg/scheduler/powerest/types.go`) and are **assumed**, with no source:

| Coefficient | Default | Variable |
|---|---|---|
| `CPUUtilCoeff` | 0.7 | `MARGINAL_CPU_UTIL_COEFF` |
| `GPUUtilCoeffStandard` | 0.65 | `MARGINAL_GPU_UTIL_COEFF_STANDARD` |
| `GPUUtilCoeffPerformance` | 0.85 | `MARGINAL_GPU_UTIL_COEFF_PERFORMANCE` |

`DefaultCoefficients` also sets fallbacks for missing hardware data: 3.5 W per core, and 350 W (NVIDIA), 400 W (AMD) or 350 W (other) per GPU, all assumed.

## Scoring formula

```text
projectedPower = measuredPower + podMarginalPower
headroomScore  = min(100, (cappedPower - projectedPower) / cappedPower x 100)
coolingStress  = NodeTwin.status.predictedCoolingStressScore (0 to 100)
clusterTrend   = sum of the powerTrend of every non-stale node (W/min)
trendScale     = 2.0 if |clusterTrend| > 500 else 6.0
trendBonus     = -clamp(powerTrend / trendScale, -25, 25)

score = headroomScore x 0.7
      + (100 - coolingStress) x 0.15
      + trendBonus
      + profileBonus
      + pressureRelief
```

| Term | Weight | Range | What it does |
|---|---|---|---|
| `headroomScore x 0.7` | 70 % | negative to +70 | favors nodes with room in their budget after this pod is placed; negative when the pod would exceed the budget, so the node is penalized, not just zeroed |
| `(100 - coolingStress) x 0.15` | 15 % | 0 to +15 | penalizes thermally stressed nodes: 15 points at stress 0, 0 at stress 100 |
| `trendBonus` | 25 points | -25 to +25 | rewards nodes whose power is falling and penalizes rising ones; `trendScale` 6.0 at steady state, 2.0 during cluster-wide bursts (`|clusterTrend|` above 500 W/min) |
| `profileBonus` | 10 points | 0 or +10 | +10 for a standard pod on an eco node, steering non-critical work toward energy-saving nodes |
| `pressureRelief` | 30 points | -30 to 0 | a standard pod on a performance node loses up to 30 points when performance nodes are congested ([below](#adaptive-performance-pressure-relief)) |

Every weight, the 500 W/min burst threshold, the trend scales and the bonus sizes are **assumed** in `scoreNode` (`cmd/scheduler/main.go`), with no source. [Scoring Formula Validation](https://joulie-k8s.github.io/Joulie/main/docs/experiments/scoring-formula-validation/) set out to compare the formula with standard Kubernetes bin-packing on 2,500 nodes, its results do not stand (the page says why), and it is being redone.

The score is clamped to [0, 100], and `extenderPriority` turns it into the extender API's priority from 0 to 10, rounded. kube-scheduler multiplies that priority by the extender's `weight` and by 10 and adds it to its own plugin scores, each 0 to 100 times the plugin's weight.

Examples:

- A node with a 600 W budget, 300 W measured, a pod adding 50 W, cooling stress 20, flat trend: headroomScore = (600 - 350) / 600 x 100 = 41.7; score = 41.7 x 0.7 + (100 - 20) x 0.15 = 29.2 + 12.0 = 41.2.
- An empty, uncapped, cool eco node for a standard pod: 100 x 0.7 + 100 x 0.15 + 0 + 10 = 95.

## Projected headroom

Headroom is computed against the node's capped power budget, not its TDP, after subtracting the pod's marginal power. So eco nodes (capped at, say, 60 %) run out of headroom sooner and are deprioritized for heavy work; GPU-heavy pods add more marginal watts, so nodes near their cap are penalized more for GPU pods than for CPU-only ones; and a pod that would push the node over its cap gives a negative headroomScore, which after clamping can leave the node at score 0, the last choice.

Without a power measurement (`nodeCappedPowerW` 0 or no `powerMeasurement` block) the extender uses the twin's `predictedPowerHeadroomScore` instead.

## Stale twin fallback

A node whose `NodeTwin` `lastUpdated` is older than `TWIN_STALENESS_THRESHOLD` (5 min) gets a neutral score of 50 (`isTwinStale`), so a controller manager that stopped updating does not steer placement. A node with no `lastUpdated` is stale too, and a node with no `NodeTwin` state also gets 50. `joulie_scheduler_stale_twin_data{node}` is 1 for such a node.

## Adaptive performance pressure relief

For a standard pod on a performance node:

```text
score -= perfPressure x 0.3
perfPressure = average of (100 - predictedPowerHeadroomScore) over every non-stale performance node
```

`perfPressure` is computed once per scoring batch (`computePerfPressure`). At full saturation (100) it subtracts 30 points on performance nodes, steering standard pods toward eco nodes and keeping performance capacity for performance pods; with idle performance nodes (0) there is no penalty and standard pods spread normally.

## PUE and facility signals

The extender does not weight marginal power by PUE. `NodeTwin.status.estimatedPUE`, derived from cooling stress ([Cooling and PUE](Cooling-and-PUE#estimated-pue)), is reserved and no score reads it, nor does any score read PSU stress. Facility metrics (`ENABLE_FACILITY_METRICS=true` on the controller manager) reach the score only through the cooling stress term: the twin scales cooling stress with the most local ambient temperature it reads, so a node in a warm zone scores lower for the same power. The cooling term is the intended proxy for marginal facility overhead: when a node's cooling stress is high, more work there would cost the cooling more, and at stress 80 the term gives 3 points instead of 15, so such nodes lose appeal even with spare headroom. The measured PUE, `(IT power + cooling power) / IT power`, is logged by the controller manager and can be plotted from `joulie_twin_facility_*`.

## Summary

| Condition | Effect |
|---|---|
| performance pod, eco or draining node | rejected by the filter |
| standard pod, any node | allowed |
| unknown node (no `NodeTwin`), any pod | allowed, neutral score 50 |
| stale `NodeTwin` | neutral score 50 |
| high headroom, low cooling stress, falling power | high score |
| pod would exceed the cap | low score (negative headroomScore) |
| standard pod, eco node | +10 |
| standard pod, performance node under pressure | down to -30 |
| heavy pod on a nearly full node | low score (marginal power eats headroom) |
| light pod on the same node | higher score |

## What the extender does not do

It runs no digital twin simulation per decision, performs no live migration or eviction, does not override Kubernetes resource fits (it only takes part in the filter and prioritize hooks), and makes no decision about pods already running.
