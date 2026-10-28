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

Reads (telemetry, `/state`, gauges) report the node as the last step left it and never advance it; a control only sets targets. Energy is the integral of the instantaneous CPU and GPU power over the substeps. Before this design, the reported energy of a run ran 18 to 51 % below the integral of its power and changed between identical runs (`simulator/CHANGES.md`, row "stepNode").

The 100 ms substep stays below the shortest default time constant, the 150 ms GPU cap lag: each lag is one clamped Euler step `x + (target - x) x min(1, h / tau)`, which reaches its target in a single step once `h >= tau` (`physMaxSubstep` comment, `simulator/cmd/simulator/nodephys.go`). The decay that step gives is `exp(-h / tau_eff) = 1 - h / tau`; `hwcalib fit -substep` uses that relation to convert a settling time measured on a simulated source (website page "Calibration").

## Starting at regime: prefill, window and measurement

This section describes the next release; `main` has none of it (see [Home](Home)).

Experiments 01 to 03 measure the cluster after its ramp-up and before its drain. `shape_trace` (`experiments/02-heterogeneous-benchmark/scripts/05_sweep.py`) rewrites the trace before a run:

1. **Prefill** (`workload.prefill_sec`, 1500 s): the trace is read as if it had already run that long without queueing. A job submitted at offset `t < 1500` is submitted at once, with the work it would have done in `1500 - t` seconds removed (`cores x base` CPU units and `max(0.1, GPUs) x base` GPU units per second); a job that would have finished is dropped.
2. **Shift**: every later job keeps its offset less 1500 s.
3. **Window** (`workload.arrival_window_sec`, 900 s): jobs submitted after `prefill + window` are dropped; the run lasts the window and stops before the cluster drains.
4. **Measurement** from `run.measure_from_sec` (120 s) to the end of the window.
5. **GPU utilisation scale** (`gpu_util_scale`, 1.45 in 02 and 03): each GPU job's `gpuUtilization` is multiplied, at most 1, "since the generated GPU jobs use about half the GPUs they request" (`experiments/README.md`).

Prefill assumes no queueing during the virtual 1500 s, so jobs longer than the prefill make the backlog creep during the window; each report lists it. The utilisation each experiment runs at comes from `experiments/kwok-cluster/size_load.py` and the gates of `04_run_one.py`, described in `experiments/README.md`, "Sizing the load".

## Two engines

`SIM_WORKLOAD_MODEL` selects the legacy engine (bare pods, outside emulate mode) or v1 (`batch/v1` Jobs, emulate mode). Their GPU rates differ as shown above; in v1 the speed of a job is the throughput of the emulated hardware under the limits the agent wrote, and a job that cannot progress is reported stalled, never completed by force (website page "Workload Simulator").
