# Workload generation

`workloadgen` (`simulator/cmd/workloadgen/main.go`) writes synthetic traces of AI cluster workloads: JSON Lines with one `type=workload` record per logical workload and one `type=job` record per pod. This page gives every distribution it samples, its parameters, and which of them a published study supports. The generator is a prior shaped by studies of production GPU clusters, not a fit to any trace. Code references name the symbol first, then its file (see [Home](Home) for which code); `main.go` is `simulator/cmd/workloadgen/main.go` throughout.

A converter from historical datacentre traces ([#110](https://github.com/joulie-k8s/Joulie/issues/110)) would replace these assumed distributions with measured workloads.

## Which traces the experiments use

Experiments 01 to 03 call `workloadgen --schema-version v2` in the default mode (`generate_canonical_seed_trace`, `experiments/02-heterogeneous-benchmark/scripts/05_sweep.py`), keep only some workload types (experiment 02: `debug_eval`, `single_gpu_training`, `cpu_preprocess`, `cpu_analytics`; `workload.allowed_workload_types`, `experiments/02-heterogeneous-benchmark/configs/benchmark-40n.yaml`), multiply the work of every job by `workload.work_scale` (`generate_canonical_seed_trace`, `05_sweep.py`) and their GPU utilisation by `gpu_util_scale` (1.45, at most 1). The v3 schema, the default of the generator, sizes work differently ([Work units](#work-units)).

## Sampling order (default mode)

For each logical workload (`sampleLogicalWorkload`, `main.go`): arrival time, then whether it uses GPUs, its family, its GPU count, its classes, its performance or standard intent, its shared profile, its duration, and its pods.

## Arrivals

Inter-arrival times are exponential with mean `--mean-inter-arrival-sec` divided by an hourly multiplier (`nextArrivalOffset`, `main.go`), a non-homogeneous Poisson process with a piecewise constant rate:

| Hour | 00 | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Multiplier | 0.15 | 0.12 | 0.10 | 0.10 | 0.12 | 0.20 | 0.40 | 0.65 | 0.85 | 1.00 | 1.00 | 0.95 | 0.80 | 0.85 | 1.00 | 1.00 | 0.95 | 0.85 | 0.65 | 0.50 | 0.40 | 0.30 | 0.22 | 0.18 |

(`hourlyArrivalMultiplier`, `main.go`.) The multiplier never goes below 0.05.

- **Burst**: on a day drawn with `--burst-day-probability` (default 0.25), one hour among 10, 11, 14, 15, 16 has its multiplier scaled by `--burst-multiplier` (2.0) and raised by `--burst-mean-jobs` / 16 (8 / 16) (`isBurstHour`, `main.go`).
- **Dip**: on a day drawn with `--dip-day-probability` (0.30), one hour among 3, 4, 5, 19, 20, 21 is scaled by `--dip-multiplier` (0.08) (`isDipHour`, `main.go`).
- `--time-scale` maps trace seconds onto the simulated hour of day.

Source: the Helios study of SenseTime's GPU clusters (Hu et al., SC'21) reports that in all its clusters the hourly GPU job submissions follow one daily pattern: "the number drops to the lowest point at night (sleep), and experiences a slight drop around 12pm (lunch) and 6pm (dinner)" [HELIOS-SC21]. The table reproduces that shape (the night trough, the dip at 12). **The values of the table, the burst and dip probabilities, multipliers and hours are assumed**; no study gives them.

## Families and classes

A workload uses GPUs with probability `--gpu-ratio` (0.80 by default; 0.75 in experiment 02).

| Family | Share | CPU class | GPU class | Gang |
|---|---|---|---|---|
| `debug_eval` | 45 % of GPU workloads | `cpu.mixed` | `gpu.memory_bound` | no |
| `single_gpu_training` | 25 % | `cpu.mixed` | `gpu.compute_bound` | no |
| `distributed_training` | 14 % | `cpu.mixed` | `gpu.compute_bound` | yes |
| `parameter_server_training` | 7 % | `cpu.memory_bound` | `gpu.compute_bound` | yes |
| `hpo_experiment` | 9 % | `cpu.mixed` | `gpu.mixed` | no |
| `cpu_preprocess` | 75 % of CPU-only workloads | `cpu.memory_bound` | none | no |
| `cpu_analytics` | 25 % | `cpu.compute_bound` | none | no |

(`sampleWorkloadType`, `main.go`; `classesForType`, `main.go`.) **Shares and class assignments are assumed.**

**Intent class** (`sampleIntentClass`, `main.go`): `performance` with probability `--perf-ratio` (0.30), multiplied by `--compute-bound-perf-boost` (3.5, capped at 1) when the CPU or GPU class is compute-bound; otherwise `standard`. Assumed.

## GPU count

`P(1) = 0.80`, `P(2) = 0.10`, `P(4) = 0.07`, `P(8) = 0.03`, whatever the family (`sampleTotalGPUs`, `main.go`); `--min-gpu-request` raises the floor. **Assumed**: no study in the references gives this distribution.

## Duration

Lognormal, `exp(ln(median) + sigma x N(0, 1))` (`logNormalApprox`, `main.go`), clamped (`sampleDurationSec`, `main.go`):

| Family | Median | sigma | Clamp |
|---|---|---|---|
| `debug_eval` | 206 s | 1.0 | 30 s to 1000 s |
| `single_gpu_training` | 2 h | 1.0 | 15 min to 7 d |
| `distributed_training` | 4 h, x1.2 from 4 GPUs | 1.2 | 20 min to 14 d |
| `parameter_server_training` | 3 h | 1.1 | 15 min to 7 d |
| `hpo_experiment` | 2 h | 1.0 | 20 min to 3 d |
| `cpu_preprocess` | 15 min | 0.8 | 2 min to 8 h |
| `cpu_analytics` | 30 min | 0.9 | 5 min to 24 h |

Source for 206 s: Helios reports that "the median execution time of GPU jobs is 206s", against an average of 6,652 s for GPU jobs and 629 s for CPU jobs [HELIOS-SC21]. That median is over all GPU jobs of the trace; the generator applies it to one family only. **Every other median, every sigma and every clamp is assumed.**

## Utilisation and bottleneck signals

Requests decide placement; the profile decides power and slowdown (`sampleSharedProfile`, `main.go`).

**GPU utilisation**: a mean by GPU count (`gpuUtilMeanBySize`, `main.go`), lowered by 0.10 for `debug_eval` and `parameter_server_training`, 0.08 for `distributed_training`, 0.05 for `hpo_experiment`, then spread uniformly by up to 0.12 (0.16 from 4 GPUs).

| GPUs | Mean in the code | Philly, Table 3, "All" column [PHILLY-ATC19] |
|---|---|---|
| 1 | 0.5238 | 52.38 % |
| 2 | 0.50 | no row |
| 4 | 0.4518 | 45.18 % |
| 8 | 0.5899 | 58.99 % |
| more than 8 | 0.4039 | 40.39 % (16 GPUs) |

Jeon et al., "Analysis of Large-Scale Multi-Tenant GPU Clusters for DNN Training Workloads", USENIX ATC'19, Table 3, "Mean GPU utilization for different job sizes" [PHILLY-ATC19]. The 2-GPU value 0.50 is **assumed** (the table has no 2-GPU row), as are the per-family offsets and the spread. The generator never samples more than 8 GPUs, so the 16-GPU row is unused.

**CPU utilisation**, uniform: `cpu_preprocess` 0.50 to 0.75, `cpu_analytics` 0.75 to 0.95, `debug_eval` 0.20 to 0.40, `single_gpu_training` 0.20 to 0.45, `distributed_training` 0.15 to 0.35, `parameter_server_training` 0.20 to 0.40, `hpo_experiment` 0.15 to 0.35. Assumed.

**Memory intensity** (`sampleMemoryIntensity`, `main.go`), uniform: `cpu_preprocess` and `parameter_server_training` 0.70 to 0.92, `debug_eval` 0.55 to 0.85, `distributed_training` 0.45 to 0.75, `hpo_experiment` 0.35 to 0.70, `single_gpu_training` 0.30 to 0.60, `cpu_analytics` 0.20 to 0.45. Assumed.

**IO intensity** (`sampleIOIntensity`, `main.go`): `cpu_preprocess` 0.10 to 0.30, `debug_eval` 0.05 to 0.20, others by class. Assumed.

**CPU feed intensity** of GPU jobs (`sampleCPUFeedIntensity`, `main.go`): `debug_eval` 0.15 to 0.35, `single_gpu_training` 0.25 to 0.55, `distributed_training` 0.35 to 0.70, `parameter_server_training` 0.40 to 0.75, `hpo_experiment` 0.20 to 0.45. Assumed.

How the simulator uses these signals is on [CPU power model](CPU-Power-Model#throughput-multiplier-and-the-knee), [GPU power model](GPU-Power-Model#the-capped-board-model) and [Simulator time and work](Simulator-Time-and-Work).

## Pods and requests

(`buildPodsForWorkload`, `main.go`.)

| Family | Pods |
|---|---|
| `single_gpu_training`, `debug_eval` | 1 worker with all the GPUs |
| `distributed_training` | 1 CPU-only launcher, `G` workers with 1 GPU each |
| `parameter_server_training` | 1 CPU-only parameter server (2 from 4 workers), `G` workers with 1 GPU each |
| `hpo_experiment` | 1 controller, 2 to 4 trials (2 to 8 from 4 GPUs) with 1 GPU each |
| `cpu_preprocess`, `cpu_analytics` | 1 CPU-only pod |

Requests, lognormal and clamped (`sampleCPUPerGPU`, `main.go`; `sampleMemoryPerGPU`, `main.go`):

- CPU per GPU pod: median 2 (`debug_eval`, `hpo_experiment`), 4 (training), 5 (`parameter_server_training`), sigma 0.35, 1 to 16 cores.
- CPU-only pods: `cpu_preprocess` median 16 (4 to 64), `cpu_analytics` 32 (8 to 128).
- Memory: 2 GiB plus a per-GPU share with median 4 to 14 GiB by family.

All assumed. A GPU pod requests `nvidia.com/gpu`, or `amd.com/gpu` for the share `--amd-gpu-ratio` of GPU workloads (`pickGPUResourceName`, `main.go`).

## Work units

**v3** (default of the generator): every pod of a workload gets

```text
cpuUnits = durationSec x cpuRequest x baseSpeed
gpuUnits = durationSec x gpuRequest x baseSpeed
```

(`v3Work`, `main.go`), so its ideal runtime at full speed equals the workload's `durationSec` on a simulator with the same `SIM_BASE_SPEED_PER_CORE` (`--base-speed-per-core`, default 1.0).

**v2** (the experiments): `cpuUnits = duration x cpuRequest x max(0.10, cpuUtil) x --cpu-work-rate-per-core x roleShare`, and the same for GPUs (`appendWorker` in `buildPodsForWorkload`, `main.go`), where the role share splits the work of a multi-pod workload (0.25 for a launcher, 0.9 / workers for each worker, ...). A v2 job therefore runs for less than its `durationSec` in proportion to its utilisation; the experiments then rescale all work with `work_scale`.

## Diurnal mode

`--mode diurnal` (`diurnalRecords`, `main.go`, and its comment) samples single-pod jobs on a cosine day and night rate, trough at 4 AM and peak at 4 PM, peaking at `--diurnal-peak-rate` jobs per simulated minute, with a 10 % chance of a burst. Assumed; it matches the script of experiment 04 (experiment 04's `experiments/04-scoring-formula-validation/sim_24h_pue.py`), not a study.

## Not modelled

No network or storage bandwidth, one profile per workload with no phases, no fit to Helios, Philly or Alibaba traces.
