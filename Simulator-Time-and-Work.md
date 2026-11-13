# Simulator time and work

How the simulator measures work, how fast a job advances, which clock the physics and the jobs run on, and how the experiments start a run at regime (prefill). These are design choices of the simulator: no external source defines them, and none is cited. Every CPU core and every GPU does the same work per second whatever its model; per-device speed is [#107](https://github.com/joulie-k8s/Joulie/issues/107). Code references name the symbol first, then its file (see [Home](Home) for which code).

## Work units and base speed

A job carries abstract work: `work.cpuUnits` and `work.gpuUnits` in its trace record ([Workload generation](Workload-Generation#work-units)). At full speed one requested core, or one requested GPU, does `SIM_BASE_SPEED_PER_CORE` units per second (default 1.0, `baseSpeedCore` in `newWorkloadEngine`, `simulator/cmd/simulator/main.go`; the experiments set 2.0 through `simulator.base_speed_per_core`). A unit has no physical meaning: it is a core-second, or GPU-second, at a base speed of 1.

`Rates` (`simulator/pkg/workload/rates.go`) gives a running job's rates in units per second:

```text
CPU:  req_cpu x base x clamp01(1 - S_cpu x impact x (1 - cpuMul)) x cpuShare
      impact = clamp01(0.60 cpuUtil + 0.25 (1 - memoryIntensity) + 0.15 (1 - ioIntensity))   (cpuThrottleFactor, rates.go)
GPU (legacy engine): max(0.1, req_gpu) x base x gpuMul x feed x gpuShare
GPU (v1 engine):     max(0.1, req_gpu) x base x (1 - S_gpu (1 - gpuMul)) x feed x gpuShare
feed = clamp01(1 - (1 - cpuMul) x cpuFeedIntensity x S_cpu)                                 (cpuFeedFactor, rates.go)
```

- `cpuMul` and `gpuMul` are the throughput multipliers of the node's CPU and GPUs under their present caps ([CPU power model](CPU-Power-Model#throughput-multiplier-and-the-knee), [GPU power model](GPU-Power-Model#the-capped-board-model)), 1 while no cap binds.
- `S_cpu` and `S_gpu` are the trace's sensitivities, 1 when the record has none (every v3 trace by default).
- A GPU cap costs a job once, through `gpuMul` (`simulator/CHANGES.md`, "A GPU cap slows a job once").
- With `k` jobs on a node in the legacy engine, each gets a fair share (`cpuShare`).
- The coefficients 0.60, 0.25, 0.15 and the 0.1 GPU floor are assumed.

A job completes when both its CPU and GPU units run out; the pods of a gang workload advance only while all of them run.

## Two clocks

**Jobs advance in wall time.** In Kubernetes mode a job's units go down by its rate times the wall seconds since the last workload tick. There is no time scale on job progress: "a job advances `base_speed_per_core` work units per requested core (or GPU) per wall second, and `time_scale` only maps wall-clock offsets onto the simulated day" (`experiments/README.md`, "Sizing the load").

**Arrivals map to a simulated day.** The generator's `--time-scale` (and the experiments' `run.time_scale`, 120) multiplies a submit offset before it picks the hour of day of the arrival multiplier (`nextArrivalOffset`, `simulator/cmd/workloadgen/main.go`). With a time scale of 120, 900 wall seconds of arrivals span 30 simulated hours of the daily pattern, while each job still runs its work in wall seconds. So a run compresses the day of arrivals, not the jobs; the load the cluster sees is set by `work_scale` and the sizing rule of `experiments/README.md`.

**Physics advances in simulated time, in substeps.** A modelled node moves only in a physics step (`stepNode`, `simulator/cmd/simulator/nodephys.go`):

| Mode | What steps the nodes | Step | Longest substep |
|---|---|---|---|
| Kubernetes (KWOK) | the physics tick, every `SIM_PHYSICS_TICK` (1 s) | wall time since the last tick | 100 ms (`physMaxSubstep`, `simulator/cmd/simulator/nodephys.go`) |
| Emulate mode | the emulator's tick, `SIM_EMULATE_TICK` | time between two snapshots | 100 ms |
| Standalone | each standalone tick | `SIM_SA_DT` seconds of virtual time | `SIM_SA_SUBSTEP` (default `SIM_SA_DT`) |

Reads (telemetry, `/state`, gauges) report the node as the last step left it and never advance it, so reading a node more or less often never changes its behaviour; a control only sets targets, and its response, like every read until the next step, shows the cap and the power the last step left. Each node carries `simTime` in `/state/{node}`: the simulated time its physics has reached. In emulate mode the emulator's tick steps only the nodes outside the cluster spec this way. Energy, in `/debug/energy` and in the timeseries, is the integral of the instantaneous CPU and GPU power over the substeps, not of the averaged telemetry signal. Before this design, the reported energy of a run ran 18 to 51 % below the integral of its power and changed between identical runs (`simulator/CHANGES.md`, row "stepNode").

The 100 ms substep stays below the shortest default time constant, the 150 ms GPU cap lag: each lag is one clamped Euler step `x + (target - x) x min(1, h / tau)`, which reaches its target in a single step once `h >= tau` (`physMaxSubstep` comment, `simulator/cmd/simulator/nodephys.go`). The decay that step gives is `exp(-h / tau_eff) = 1 - h / tau`; `hwcalib fit -substep` uses that relation to convert a settling time measured on a simulated source ([Hardware calibration](Hardware-Calibration#settling-times-and-the-substep-correction)).

## Starting at regime: prefill, window and measurement

Experiments 01 to 03 measure the cluster after its ramp-up and before its drain. `shape_trace` (`experiments/02-heterogeneous-benchmark/scripts/05_sweep.py`) rewrites the trace before a run:

1. **Prefill** (`workload.prefill_sec`, 1500 s): the trace is read as if it had already run that long without queueing. A job submitted at offset `t < 1500` is submitted at once, with the work it would have done in `1500 - t` seconds removed (`cores x base` CPU units and `max(0.1, GPUs) x base` GPU units per second); a job that would have finished is dropped.
2. **Shift**: every later job keeps its offset less 1500 s.
3. **Window** (`workload.arrival_window_sec`, 900 s): jobs submitted after `prefill + window` are dropped; the run lasts the window and stops before the cluster drains.
4. **Measurement** from `run.measure_from_sec` (120 s) to the end of the window.
5. **GPU utilisation scale** (`gpu_util_scale`, 1.45 in 02 and 03): each GPU job's `gpuUtilization` is multiplied, at most 1, "since the generated GPU jobs use about half the GPUs they request" (`experiments/README.md`); a sizing choice.

Prefill assumes no queueing during the virtual 1500 s, so jobs longer than the prefill make the backlog creep during the window; each report lists it. The utilisation each experiment runs at comes from `experiments/kwok-cluster/size_load.py` and the gates of `04_run_one.py`, described in `experiments/README.md`, "Sizing the load".

## Two engines

`SIM_WORKLOAD_MODEL` selects the legacy engine (bare pods, outside emulate mode) or v1 (`batch/v1` Jobs, emulate mode). Their GPU rates differ as shown above; in v1 the speed of a job is the throughput of the emulated hardware under the limits the agent wrote, and a job that cannot progress is reported stalled, never completed by force (website page "Workload Simulator").

| | legacy (outside emulate mode) | v1 (emulate mode) |
|---|---|---|
| Started by | `SIM_WORKLOAD_TRACE_PATH`, replayed from startup | the run API, or `SIM_WORKLOAD_TRACE_PATH` as an implicit run |
| Kubernetes objects | one bare pod per job | one `batch/v1` Job per group (`workloadId`, `podRole`, submit offset), Indexed when larger than one, `backoffLimit: 0`, deleted `SIM_WORKLOAD_JOB_TTL` after it finishes |
| Class | inferred from the pod's affinity: `performance` when it avoids eco nodes, `standard` otherwise; completions are counted per class | the trace's `intentClass`, declared by the annotation `joulie.io/workload-class` (`SIM_WORKLOAD_INTENT`) |
| Placement | `type=kwok` and the KWOK toleration | the trace's placement, plus the selector `sim.joulie.io/cluster=<spec>` and the KWOK toleration |
| Completion | the pod is deleted | the pod is annotated `sim.joulie.io/complete: "true"` and KWOK's `pod-complete` Stage moves it to `Succeeded` |
| A job that cannot progress | completed by force after `SIM_WORKLOAD_STALL_FORCE_COMPLETE` (120 s) | reported as stalled (`joulie.sim.job.stalled`, `joulie.sim.run.stalled`), never completed |
| Creates per tick | 20 | no cap |
| Speed | the node model's frequency scale and GPU cap ratio | the throughput of the emulated hardware the job runs on, under the limits the agent wrote |
| Energy | node and cluster totals at `/debug/energy` | each node's energy ledger delta, attributed per job and class by the jobs' requests; the unrequested share of idle package power is class `idle` |
| Results | `joulie_sim_job_*` counters at `/metrics` | OTLP JSON Lines in the run directory, plus the run API's status |

In a v1 run a job is submitted at the first tick after its create call returns, scheduled at the first tick that sees its pod bound, and done at the tick its work runs out, so its times are exact to one `SIM_EMULATE_TICK`. A finish with cleanup deletes the run's Job objects or bare pods by the run's label, one call per namespace. The v1 engine needs the emulated nodes, so `v1` without emulate mode, and `legacy` with it, stop the start.

## What a job carries

Each running job tracks its requested CPU cores and GPUs (GPUs optional), its total and remaining CPU and GPU work (`CPUUnitsTotal`, `CPUUnitsRemaining`, `GPUUnitsTotal`, `GPUUnitsRemaining`), its CPU and GPU sensitivity and target utilisation in `[0,1]`, its CPU and GPU workload classes, and its memory, IO and CPU feed intensities in `[0,1]`. A trace record without `sensitivity` has `S_cpu = S_gpu = 1`: a cap slows the job in full. In the legacy engine the GPU cap counts once, through `gpuMul`, and `S_gpu` does not change the GPU speed; under v1 the cap costs `1 - S_gpu x (1 - gpuMul)`, as in `Rates` above.

The remaining runtime at an instant is about `CPUUnitsRemaining / (cpuSpeed / max(1, k))` with `k` jobs on the node. As the frequency scale falls under a cap or a throttle, speed drops and completion time rises, by workload:

- CPU compute-bound jobs slow down strongly under CPU throttling; memory-bound and IO-bound jobs more gently.
- GPU compute-bound jobs slow down strongly under GPU caps; memory-bound and bandwidth-bound jobs less for the same cap.
- CPU throttling still slows GPU jobs whose `cpuFeedIntensityGpu` is high.

## Coupling with the hardware model

Every node tick, the simulator aggregates from the jobs running on the node a demand-weighted `cpuUtilization` and `gpuUtilization`, and weighted `memoryIntensity`, `ioIntensity` and `cpuFeedIntensityGpu`, and passes them to the CPU and GPU models (the node state also carries the aggregated `memoryIntensity`, `ioIntensity` and `cpuFeedIntensity`). The same cap therefore has a different effect on different work:

- high `memoryIntensity` lowers CPU switching activity, so power rises more slowly with utilisation and throughput degrades more gently under DVFS or RAPL ([CPU power model](CPU-Power-Model#analytic-model));
- high `ioIntensity` softens the CPU's sensitivity to throttling further;
- high `cpuFeedIntensityGpu` makes GPU jobs sensitive to CPU throttling, because the CPU side becomes part of the bottleneck;
- high `memoryIntensity` on a GPU job moves it toward the memory-bound regime, where a moderate cap often costs less throughput than on compute-bound kernels.

The exported CPU and GPU powers are averages over a telemetry window, and temperature follows a first-order lag with thermal throttling off by default: [CPU power model](CPU-Power-Model#telemetry-and-temperature), [GPU power model](GPU-Power-Model#telemetry) and [GPU power model](GPU-Power-Model#temperature).

## Peer transfers

A v1 job whose trace record gives `workloadProfile.peerTransferIntensity` `p > 0` and that holds `n >= 2` GPUs of its node moves data between them. Each step it loads the emulated node with a ring of `n` copies over its GPUs in ascending order, GPU `k` to the next and the last to the first (two GPUs send to each other), each demanding `p x peerLinkGBps`, the `gpus.transfer.peerLinkGBps` of the node's hardware profile. The node gives each copy a rate: the copies into one GPU share its link, and with the receiver gate on (`SIM_GPU_RECEIVER_GATE`, website page "Hardware Modeling", "Peer transfers") a gated receiver lets through only a fraction of it. With `g` the lowest ratio of delivered to demanded rate over the job's ring, since a ring moves at its slowest link, the job's GPU rate becomes:

```text
max(0.1, req_gpu) x base x 1 / ((1 - p) / thr + p / g) x feed x gpuShare
thr = 1 - S_gpu x (1 - gpuMul)        (the v1 GPU factor of Rates)
```

(`peerFactor` in `Rates`, `simulator/pkg/workload/rates.go`; the factor is `thr` bit for bit when `p` is 0, and 0 when `thr` or `g` is 0.) 
`p` is the share of the job's GPU time spent on its copies, which a cap does not slow, and `1 - p` the share spent on work. Copies that get their demand (`g = 1`) cost nothing beyond the work the trace already sizes. A job with `p = 0`, the default for a record without the key, a job on one GPU, a job on a node whose profile has no peer link, and every legacy job make no copies.
