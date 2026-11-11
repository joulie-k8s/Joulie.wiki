# Benchmark experiments

The detail behind the cluster benchmarks of the user docs ([Experiments](https://joulie-k8s.github.io/Joulie/main/docs/experiments/)): what each one ran, why its setup is what it is, and the longer reading of its results. Each experiment's full report, with every table and its sources, is its `REPORT.md` under `experiments/`. Governor presets, experiment 05, are on [Governor exploration](Governor-Exploration).

These results come from the simulator, Joulie's test bed for its behaviour (caps applied, placement, policies, governors), not evidence of energy savings. Their energy figures rest on hardware behaviour the simulator assumes: every CPU core and every GPU does the same work per second whatever its model ([#107](https://github.com/joulie-k8s/Joulie/issues/107)), and cap responses, power curves and workload intensities are assumed or fitted ([CPU power model](CPU-Power-Model), [GPU power model](GPU-Power-Model)), not measured on real nodes. What meaningful experiments need is tracked in the milestone [Evidence-based evaluation](https://github.com/joulie-k8s/Joulie/milestone/1).

## How the campaigns run

`experiments/README.md` in the repository holds the protocol a campaign follows (a reviewed static audit before any run, one batched campaign per pull request, repeats for every arm, ablations designed in, a measured window at regime, gates that stop a run), the baselines, the images and the sizing of the load. The facts the reports of experiments 01 to 03 rest on:

- **Images.** `rerun-2026-10-28`, built from commit `6cc3a1d3` (the `configs/benchmark-40n.yaml` of each experiment pins them).
- **Seeds and repeats.** 2 seeds and a repeat of the first run each (`run.repeat_first_run`), so only baseline A has a measured repeat; B's and C's own noise is unknown until every arm is repeated ([#113](https://github.com/joulie-k8s/Joulie/issues/113)).
- **At regime.** Measured after the ramp-up and before the drain: the trace is prefilled (`workload.prefill_sec`), the run stops at the end of arrivals, and the report measures from `run.measure_from_sec` to it ([Simulator time and work](Simulator-Time-and-Work#starting-at-regime-prefill-window-and-measurement)).
- **Baselines.** A: the simulator only, no power management. B: Joulie with the static partition policy. C: Joulie with the queue-aware policy. Every baseline runs the same jobs at the same times with the same work.
- **Caps against placement.** Separating the effect of the caps from the effect of the placement takes runs of B and C with their eco caps off (step 4 of the protocol); none of the reports below has them yet ([#113](https://github.com/joulie-k8s/Joulie/issues/113)).

## 01 CPU-only benchmark

KWOK, 40 nodes, run on 2026-10-28; report `experiments/01-cpu-only-benchmark/REPORT.md`. B runs 19 of the 40 nodes as performance nodes.

**Setup rationale.**

- **Power models.** The EPYC 9655 and 9965 nodes run their SPECpower curves ([Hardware catalog](Hardware-Catalog#measured-node-curves-specpower_ssj2008)); the 9375F, with no published curve, runs the analytic model at a peak of sockets x TDP. A cap lowers the frequency, and the dynamic power falls with `f^1.43` (`SIM_BETA_FREQ`, fitted to published caps; [CPU power model](CPU-Power-Model#measured-curve-model)).
- **Caps.** Eco nodes are capped at 60 % of sockets x TDP: 480 W on the 9655 nodes, 600 W on the 9965 and 384 W on the 9375F.
- **Load.** The CPU utilization is 0.55 to 0.58 under A.

**Reading of the results.** B and C did the same work as A and used 1.4 to 2.7 % more energy per unit, in all four pairs; A's repeat differed by 0.24 %. An accounting split by node family puts most of the difference on the EPYC 9375F family. Under B and C it does more of the work, and its dynamic energy per unit rises as that work turns compute-bound: B and C send performance jobs, mostly compute-bound, to performance nodes, which include half of the 9375F nodes.

In the simulator every core does the same work, so the 9375F's higher clock buys nothing while its power per core is several times the others' ([#107](https://github.com/joulie-k8s/Joulie/issues/107) tracks per-device speed). The eco caps bind in about a third of the eco 9655 nodes' control intervals, up to a sixth on the 9375F and almost never on the 9965. Separating the caps from the placement would take a run with the caps off ([#113](https://github.com/joulie-k8s/Joulie/issues/113)). These results rest on simulator assumptions and do not show what B and C would do on real hardware.

## 02 Heterogeneous GPU benchmark

KWOK, 41 nodes of five GPU families and CPU-only nodes, run on 2026-10-28; report `experiments/02-heterogeneous-benchmark/REPORT.md`. B runs 31 of the 41 nodes as performance nodes.

**Setup rationale.**

- **Caps.** Eco GPUs are capped at 70 % of their maximum.
- **Cap response.** Each family's throughput under a cap follows an exponent fitted to published throughput at several power limits: H100 SXM 0.43, H100 NVL 0.50, MI300X 0.62, L40S 1.20, and 1.0 for the W7900, which has no data ([GPU power model](GPU-Power-Model#per-family-parameters)).
- **Load.** The GPU utilization is 0.46 to 0.49 under A.

**Reading of the results.** B and C did not lower GPU-node energy per unit of work at this load, in all four pairs, and they kept more performance jobs waiting. A's repeat differed by 0.56 %. An accounting split by GPU family puts the difference on placement: under B and C more of the GPU work runs on the MI300X and the H100 NVL, which cost more per unit in the simulator. Against that, the H100 NVL's own dynamic energy per unit falls by 1.7 to 2.8 points.

The per-family costs differ because the simulator gives every GPU the same speed, whatever its power; on real hardware the faster GPUs do more work. Per-device speed is tracked in [#107](https://github.com/joulie-k8s/Joulie/issues/107). Separating the caps from the placement would take a run with the caps off, tracked in [#113](https://github.com/joulie-k8s/Joulie/issues/113).

## 03 Homogeneous H100 NVL benchmark

KWOK, 41 nodes: 33 H100 NVL nodes of 8 GPUs and 8 CPU-only nodes, run on 2026-10-28; report `experiments/03-homogeneous-h100-benchmark/REPORT.md`. B runs 27 of the 41 nodes as performance nodes.

**Setup rationale.** Eco GPUs are capped at 280 W, 70 % of 400 W. The H100 NVL's throughput under a cap follows the H100 PCIe's published response, `computeGamma` 0.50, since the NVL has no published data ([GPU power model](GPU-Power-Model#per-family-parameters)); measuring caps on real nodes is tracked in [#106](https://github.com/joulie-k8s/Joulie/issues/106). The GPU utilization is 0.55 to 0.58 under A.

**Reading of the results.** B and C traded power for throughput: they drew 6 to 9 % less power and did 6 to 10 % less GPU work, with more performance jobs waiting, at about the same energy per unit of work. A's repeat differed by 0.01 %. An accounting split finds two parts that cancel: the H100 NVL's dynamic energy per unit falls by 1.6 to 2.6 points, where its eco GPUs are capped, while the GPU nodes' idle power, spread over less work, adds 2.3 to 3.5. On the 8 CPU-only nodes energy per unit rose by 3 to 7 %, as in experiment 01; that rise rests on the simulator's equal speed per core ([#107](https://github.com/joulie-k8s/Joulie/issues/107)).

## 04 Scoring formula validation

**Not a valid result.** An audit of this experiment found that jobs that do not fit are dropped instead of queued, and energy is divided by the placed jobs only; the arms are mislabelled, and the selected formula never ran through the cooling model; the formula was chosen and reported on the same 8 seeds. The scripts model the cluster, the cooling and the scheduler's formula in Python and import no Joulie code, so they do not follow changes to the extender. Its results do not stand and are not published. The experiment is to be redone on the scheduling logic extracted into an importable library ([#122](https://github.com/joulie-k8s/Joulie/issues/122)), as a behaviour scenario ([#115](https://github.com/joulie-k8s/Joulie/issues/115)).

What follows describes what was run, so that the redo can be compared with it. Folder: `experiments/04-scoring-formula-validation/`, report `REPORT.md` there.

**Objective.** Test whether Joulie's energy-aware scheduling formula improves energy efficiency compared to standard Kubernetes bin packing (MostAllocated), using a Modelica FMU (DXCooled Airside Economizer) for the cooling and PUE. Two scales: a small cluster (28 nodes) for formula tuning and component selection, and a large one (2,500 nodes) for the main runs with H100 GPUs.

**Large cluster (main runs).**

| Item | Value |
|---|---|
| Cluster | 2,000 CPU nodes (dual-socket EPYC 9654, 96 cores, 700 W TDP) and 500 GPU nodes (8x H100 SXM per node, 700 W TDP per GPU, DGX-style) |
| Peak capacity | 4.5 MW |
| Workload | Poisson arrivals with a diurnal pattern, 10 % burst probability (50 to 200 simultaneous jobs); small CPU 35 %, medium CPU 20 %, GPU training 25 %, GPU inference 12 %, large CPU 8 % |
| Duration | 48 hours at 1-minute resolution (2,880 timesteps) |
| Jobs | about 1.8M per seed |
| Climate | warm temperate, 23 °C base, +/-6 °C diurnal (Austin TX, Milan or Tokyo spring conditions) |
| Cooling | OpenModelica DXCooledAirsideEconomizer FMU (FMI 2.0 co-simulation): three cooling modes (free, partial, mechanical), variable-speed DX compressor, thermal mass, COP degradation |

**Small cluster (formula tuning).** 16 CPU nodes (96 cores, 700 W) and 12 GPU nodes (4x A100-80GB, 1,600 W), with the same workload pattern, climate and FMU.

**Schedulers compared.**

| Scheduler | Description |
|---|---|
| BASELINE | Kubernetes MostAllocated (bin packing by allocation ratios) |
| JOULIE | projected headroom (marginal power baked in) + cooling stress + adaptive trend (+/-25) |
| JOULIE-legacy | power headroom + estimated pod power + idle GPU penalty + adaptive trend |

**The Joulie formula tested.**

```text
score = projectedHeadroom * 0.7
      + (100 - coolingStress) * 0.15
      + adaptiveTrendBonus  (+-25)
```

- `projectedHeadroom` = (nodeCappedPower - measuredPower - podMarginalW) / nodeCappedPower x 100: the pod's marginal power is subtracted before scoring, not applied as a separate penalty.
- `coolingStress` = min(100, measuredPower / nodeTDP x 100), normalised against the node's TDP, not a reference constant.
- `adaptiveTrendBonus`: `trendScale` is 2.0 if |clusterTrend| > 500 W/min (burst), else 6.0 (steady state); `trendBonus` = -clamp(powerTrend / trendScale, -25, +25); `clusterTrend` is the sum of all per-node power trends (W/min).

**The legacy formula, for comparison.**

```text
score = powerHeadroom * 0.4                    # prefer nodes with more power headroom
      + (100 - coolingStress) * 0.3            # avoid thermally stressed nodes
      + (100 - psuStress) * 0.3                # avoid PSU-stressed nodes
      - clamp(estimatedPodWatts / 20, 0, 20)   # penalize high-power placements
      - idleGPUWastePenalty                     # avoid wasting idle GPU power
      - clamp(trend / trendScale, -20, 25)     # smooth power transients
```

**Scripts** (under `experiments/04-scoring-formula-validation/`):

| Script | What it does |
|---|---|
| `sim_24h_pue.py` | 48 h simulation with FMU co-simulation |
| `sweep_formulas.py` | 9-variant formula sweep |
| `compare_redesign.py` | JOULIE against legacy, several seeds |
| `fmu_compare_redesign.py` | 3-way FMU comparison |
| `compare_hybrid.py` | hybrid formula sweep |
