# GPU power model

How the simulator turns a GPU's utilisation, workload class and power cap into board power and job speed (the capped board model), the parameters each GPU family runs with and where they come from, and the clock model that emulated nodes add.

Measuring caps on real nodes ([#106](https://github.com/joulie-k8s/Joulie/issues/106)) and board power against utilization ([#108](https://github.com/joulie-k8s/Joulie/issues/108)) would replace these assumptions and fits with measurements.

Code references name the symbol first, then its file (see [Home](Home) for which code). `modelresolve.go` and `nodephys.go` are under `simulator/cmd/simulator/`, `model.go` and `gpuclock.go` under `simulator/pkg/phys/`, and the profiles under `simulator/pkg/hwemu/profiles/`.

## Defaults

Set in `defaultBaseModelFromEnv` (`modelresolve.go`), with the catalog filling the board range when no class key or variable sets it (`applyCatalogModelDefaults`, `modelresolve.go`; [Hardware catalog](Hardware-Catalog#gpus)):

| Parameter | Variable or class key | Default | Source |
|---|---|---|---|
| Maximum per board | `SIM_GPU_MAX_WATTS_PER_GPU`, `gpu.maxWattsPerGpu`; constant `defaultGPUMaxWattsPerGPU` | catalog `maxBoardPowerW`, else 300 W | catalog: vendor figures; 300 W assumed |
| Minimum cap per board | `SIM_GPU_MIN_CAP_WATTS_PER_GPU`, `gpu.minCapWattsPerGpu`; constant `defaultGPUMinCapWattsPerGPU` | catalog `minBoardPowerW`, else half the maximum, else 80 W | see [Hardware catalog](Hardware-Catalog#gpus); half the maximum and 80 W are assumed |
| Idle power per board | `SIM_GPU_IDLE_WATTS_PER_GPU`, `gpu.idleWattsPerGpu` | 30 W | assumed |
| Compute exponent | `SIM_GPU_COMPUTE_GAMMA` | 1.0 | assumed |
| Memory epsilon | `SIM_GPU_MEMORY_EPSILON` | 0.2 | assumed |
| Memory exponent | `SIM_GPU_MEMORY_GAMMA` | 1.2 | assumed |
| Cap settling time constant | `SIM_GPU_CAP_APPLY_TAU_MS` | 150 ms; 350 ms for an MI300X when unset (`stepNodeOnce`, `nodephys.go`) | see [Cap settling](#cap-settling) |
| Telemetry averaging window | `SIM_GPU_TELEMETRY_WINDOW_MS`, `gpu.telemetryWindowMs` | catalog `powerWindowMs`, else 1000 ms | NVML; the MI300X's driver; see [Telemetry](#telemetry) |
| Ambient, thermal time constant, watts per degree | `SIM_GPU_AMBIENT_TEMP_C`, `SIM_GPU_THERMAL_TAU_MS`, `SIM_GPU_WATTS_PER_DELTA_C` | 24 °C, 2500 ms, 12 W/°C | assumed |

A model whose `computeGamma`, `memoryEpsilon` or `memoryGamma` is 0 takes the same three defaults (`DefaultGPUComputeGamma`, `DefaultGPUMemoryEpsilon`, `DefaultGPUMemoryGamma`, `model.go`).

The former `gpu.powerModel` parameters (`alphaUtil`, `betaCap`) are removed: no equation read them.

## The capped board model

`CappedBoardGPUModel` (`model.go`). With `dyn = maxW - idleW` and `u` the device utilisation, `naturalPower` (`model.go`) and `Power` (`model.go`) give:

```text
P_compute(u) = idle + dyn x u^1.02
P_memory(u)  = idle + dyn x (0.35 sqrt(u) + 0.30 u)
P_natural    = w_c x P_compute + w_m x P_memory
P            = max(idle, min(P_natural, cap))
```

The class weights (`gpuBoundnessWeights`, `model.go`) start at 0.80 / 0.20 for `gpu.compute_bound`, 0.20 / 0.80 for `gpu.memory_bound` and `gpu.bandwidth_bound`, 0.50 / 0.50 otherwise; the compute weight gains `0.10 x cpuFeedIntensity`, then both are blended 0.60 / 0.40 with the job's memory intensity and normalised. At full load and zero memory intensity a compute-bound board draws `idle + 0.958 x dyn` (weights 0.88 and 0.12, the memory curve reaching 0.65).

A power limit caps the active draw, and the board never draws less than its idle power (`CappedBoardGPUModel.Power`, `model.go`); an earlier deep idle state of capped boards was removed as an artifact (`simulator/CHANGES.md`, "Artifact removals").

Throughput under a cap (`CappedBoardGPUModel.ThroughputMultiplier`, `model.go`):

```text
ratio   = cap / P_natural            (1 when the cap is above P_natural)
compute = ratio^computeGamma
memory  = 1 - memoryEpsilon x (1 - ratio)^memoryGamma
S       = (w_c x compute + w_m x memory) x (1 - thermalThrottle)
```

So a cap above what the work draws costs nothing, and memory-bound work loses less than compute-bound work at the same cap. That qualitative behaviour matches published clock sweeps: on an AMD MI250X of Frontier, a compute-oriented benchmark ran 112.8 % of its baseline time at 1500 MHz and 231.0 % at 700 MHz, while a memory-bandwidth benchmark stayed between 98.9 % and 99.7 % (Karimi et al., Table III(a)) [KARIMI-2024]. That table is a frequency cap, not a power cap, and no source in the repository fits the exponents of this model to it; every number in the formulas above (1.02, 0.35, 0.30, 0.80, 0.10, 0.60) is assumed.

The node's GPU utilisation is spread over its boards, not averaged: `ceil(u_avg x n)` boards run at the utilisation that gives the average and the rest idle (`gpuDevicePowers`, `nodephys.go`), a modelling choice. Every board of a node gets the same cap.

## Per-family parameters

`_GPU_PHYSICS` and `_GPU_PHYSICS_DEFAULTS` in `scripts/generate_heterogeneous_assets.py` hold these values per GPU product, and `make_class_rows` writes them into the node classes of the heterogeneous benchmark (experiment 02, from `experiments/02-heterogeneous-benchmark/configs/cluster-nodes.yaml`); `experiments/kwok-cluster/manifests/10-node-classes.yaml` holds the H100 NVL row alone.

| Product | `idleWattsPerGpu` | `computeGamma` | `memoryEpsilon` | `memoryGamma` |
|---|---|---|---|---|
| NVIDIA H100 NVL | 58.6 | 0.50 | 0.01 | 0.90 |
| NVIDIA H100 80GB HBM3 (SXM) | 69.6 | 0.43 | 0.01 | 0.90 |
| NVIDIA L40S | 36.3 | 1.20 | 0.01 | 1.10 |
| AMD Instinct MI300X | 120 | 0.62 | 0.20 | 1.10 |
| AMD Radeon PRO W7900 | 10.8 | 1.00 | 0.20 | 1.10 |
| any other product | 30 | 1.0 | 0.20 | 1.2 |

`idleWattsPerGpu` is the idle draw measured on real nodes (the table below), except the MI300X's 120 W, which no measurement or document gives.

The experiments' installers load these classes (`GENERATED_CLASSES` in `03_install_components.sh`), and every run fails its gate when a GPU node's model in the simulator differs from its class (`class_failures`, `04_run_one.py`). Before v0.3.0 the installers of experiments 02 and 03 loaded `experiments/kwok-cluster/manifests/10-node-classes.yaml`, the H100 NVL row alone, and every other family ran on the simulator defaults ([PR #105](https://github.com/joulie-k8s/Joulie/pull/105)).

`computeGamma` is fitted to published throughput of one system at two or more power limits: per point `ln(throughput ratio) / ln(cap / reference power)`, over points a least-squares fit through the origin in log space. A family without such data takes the generator's defaults (`_GPU_PHYSICS_DEFAULTS`, the last row), as a product missing from `_GPU_PHYSICS` does; they are the simulator's assumed defaults above. The model divides the cap by the power the job draws uncapped; the fits divide it by the board maximum or by the measured uncapped draw, which agree for work that draws the board maximum. Checked on 2026-10-27 by one research pass per family and a second that downloaded every source again and recomputed every fit.

| Product | Value | Data | Caps covered |
|---|---|---|---|
| H100 SXM | 0.43: fit 0.428 over 19 points, 0.24 to 0.57 per point, 0.35 (prefill) to 0.50 (DGEMM) by source | MLPerf Inference v3.1 and v4.0, NVIDIA closed, DGX-H100, MaxQ against MaxP: the `power_limit` of `closed/NVIDIA/configs/<benchmark>/Offline/__init__.py` and the throughput of `mlperf_log_summary.txt` [MLPERF-INF-V31] [MLPERF-INF-V40]; cuBLAS DGEMM on the H100 SXM5 94GB, Fig. 2a [UJENIYA-2026]; LLM prefill, Fig. 9a [SPLITWISE-2024] | 350 to 650 W of 700 W |
| H100 NVL | 0.50, from the H100 PCIe | No published data for the NVL. The H100 PCIe, the same GH100 silicon on a PCIe board, gives 0.508 over 12 MLPerf Inference v3.0 and v3.1 points, 0.500 without 3 pairs whose MaxQ run also changes other settings [MLPERF-INF-V30] [MLPERF-INF-V31]; 0.63 to 0.65 if those boards ran in their 310 W mode | 200 to 300 W of 350 W |
| L40S | 1.20, kept: inside the published range | L40S at one cap: MLPerf Inference v4.0 SDXL, Fujitsu at 280 W ("GPUs ran with power limitation of 280W instead of original power mode 350W", `power_settings.txt`) against MaxP L40S systems, 0.76 to 1.07, a lower bound since no MaxP draw is published [MLPERF-INF-V40]. L40 (AD102, 300 W), GROMACS: 1.03 to 1.45 at caps of 50 to 70 %, Fig. 4b [AFZAL-2025] | 80 % (L40S), 50 to 98 % (L40) |
| MI300X | 0.62 over 12 points; ResNet-50 0.78, ViT-L/16 0.74, LLaMA3-8B pre-training 0.35 | Tables 3 and 4 [MAYR-2026]. Against each workload's own uncapped draw only ViT fits the model's form (0.81) | 400 to 700 W of 750 W |
| Radeon PRO W7900 | 1.0, the generator's default | No published throughput under a power limit for any RDNA3 GPU | none |

`memoryEpsilon`: published memory-bound work draws 0.44 to 0.48 of the board maximum uncapped (STREAM Triad at 332 to 334 W on a 700 W H100, Fig. 4a [UJENIYA-2026]; LLM decode, Fig. 8b [SPLITWISE-2024]), so caps of half the maximum and above do not slow it: Triad keeps 2.18 TB/s at every cap from 300 to 700 W [UJENIYA-2026], and L40 BabelStream Triad keeps 608 GB/s from 100 to 300 W, Fig. 5b [AFZAL-2025]. The model draws more for memory-bound work (`memoryCurve` in `CappedBoardGPUModel.naturalPower`: 0.65 of the dynamic range at full utilization), so a 70 % cap binds on it a little; 0.01 keeps that from slowing it, since 0 reads as unset (the 0.2 fallback of `ThroughputMultiplier`). Below a job's own draw the sources disagree: Triad keeps 0.995 at 0.6 of its draw, LLM decode at maximum batch keeps 0.63 at 0.62 (Fig. 9b [SPLITWISE-2024]); no experiment caps that low. No AMD family has data: they take the default `memoryEpsilon`, 0.20. `memoryGamma` has no source: 0.90 on the H100s and 1.10 on the other families are assumed.

Before v0.3.0 the classes had earlier values (1.50, 1.40, 1.20, 0.85, 1.10 and `memoryEpsilon` 0.15 to 0.30), and the generator's comment named sources for them, which say:

| Claim in the comment before v0.3.0 | What the source says |
|---|---|
| H100 NVL: "~450-480W board idle / 8 GPUs", "board TBP 400W max, ~480W strap" | The NVL product brief PB-11773-001_v01 gives 400 W maximum with the 16-pin cable strapped for 450 W or 600 W, and 310 W maximum strapped for 300 W; it has no 480 W strap and no idle figure [NV-H100NVL-PB]. **No source for 60 W.** |
| H100 SXM: "~800W board idle / 8 GPUs ≈ 100W/GPU (MLCommons MLPerf Training v4.1 power submissions)" | Not found. **No source for 100 W.** |
| L40S: "NVIDIA specifies 30W idle board power, ~35W with GDDR6 retention" | The L40S product brief PB-11470-001_v02 gives 350 W default and maximum and "TBD W minimum", and no idle figure [NV-L40S-PB]. **No source for 35 W.** |
| MI300X: "AMD datasheet shows 700-750W TBP"; "~120W/GPU idle floor" | The data sheet gives a 750 W maximum TBP [AMD-MI300X-DS]; no idle figure. **No source for 120 W.** |
| W7900: "RDNA3 power floor ~25W/GPU (AMD Radeon PRO W7900 spec)" | AMD publishes the 295 W TBP [AMD-W7900]; no idle figure. **No source for 25 W.** |
| "Characterizing Power Management Opportunities on DGX H100 (NeurIPS'23 Systems Workshop): H100 compute throughput drops ~30% at 80% power cap → gamma ≈ 1.4-1.5" | A paper of a similar title exists: Patel et al., "Characterizing Power Management Opportunities for LLMs in the Cloud", ASPLOS 2024 [PATEL-2024]. It measures DGX A100 servers and mentions H100 only as future hardware; the "~30% at 80%" figure was not found in it. **No source for 1.40 and 1.50.** |
| "AMD MI300X architecture whitepaper: CDNA3 sustains ~90% compute at 85% power cap → gamma ≈ 0.85" | Not found (the CDNA 3 white paper could not be read for this check). **No source for 0.85.** |
| "GDDR6 (L40S, W7900) is more sensitive than HBM3 to clock throttling → higher memoryEpsilon" | No source given or found. **No source for any `memoryEpsilon` or `memoryGamma`.** |

The idle measurements: the emulated profiles record idle readings of real nodes, taken read-only in 2026-10, as their `physics.gpu.idleW`, and the classes above take them:

| Profile (key) | Measured idle per board | Class value before v0.3.0 |
|---|---|---|
| H100 NVL (`physics.gpu.idleW`, `nvidia-h100-nvl-8gpu.yaml`) | 58.6 W | 60 W |
| H100 SXM (`physics.gpu.idleW`, `nvidia-h100-sxm-4gpu.yaml`) | 69.6 W | 100 W |
| L40S (`physics.gpu.idleW`, `nvidia-l40s-4gpu.yaml`) | 36.3 W | 35 W |
| Radeon PRO W7900 (`physics.gpu.idleW`, `amd-radeon-pro-w7900-4gpu.yaml`) | 10.8 W | 25 W |

These are site measurements, not published sources. A public `nvidia-smi` output in a GitHub issue shows four idle L40S at P8 drawing 31 W each (`sources.cryodrgn477`, `nvidia-l40s-4gpu.yaml`). The emulated profiles run every family with `computeGamma` 1.0 and mark it "assumed" (for example `physics.gpu.computeGamma`, `nvidia-h100-nvl-8gpu.yaml`). They do not take the fitted values yet.

## Cap settling

A requested cap reaches the board through a first-order lag, one clamped Euler step per substep (`stepNodeOnce`, `nodephys.go`). The default time constant is 150 ms; an MI300X gets 350 ms when nothing sets it.

- For the MI300X, an AMD study on an 8-GPU MI300X node reports that after a 47 % cap reduction "the power manager does not cap the power immediately, but requires some time to reach the new power limit", and its controller uses "a conservative value in the hundreds of milliseconds" (Jiang et al., arXiv 2601.12241, section 2.2) [JIANG-2026]. The 350 ms is a value in that range, not a measured figure.
- No source gives the 150 ms of the other families; it is assumed.

## Telemetry

The exported GPU power is a first-order average with time constant `SIM_GPU_TELEMETRY_WINDOW_MS` (`stepNodeOnce`, `nodephys.go`); unset, the catalog's `powerWindowMs` gives it, else 1000 ms. NVML's `nvmlDeviceGetPowerUsage` returns power averaged over a one-second window on Ampere and newer GPUs except GA100, and instantaneous power on older ones [NVML]. The MI300X's driver reports the current socket power and no average (`power1_input`, `amdgpu_pm.c`; `smu_v13_0_6_ppt.c`, Linux v6.17) [LINUX-AMDGPU-SRC] [AMDSMI-POWER], so its catalog entry has 0 and its emulated profile 1 ms, the shortest window the model takes (`physics.gpu.telemetryWindowMS`, `amd-instinct-mi300x-8gpu.yaml`). The 1 s window on the W7900 and the Intel boards is assumed: no vendor publishes theirs.

## Temperature

Each board heads for `ambient + P / wattsPerDeltaC` (`stepNodeOnce`, `nodephys.go`); a 750 W board running compute-bound work draws about 720 W and heads for 24 + 720 / 12 = 84 °C, above the former 82 °C default start. The constants are not calibrated against any board.

Throttling is off by default: `gpu.thermalThrottleStartC` and `gpu.thermalThrottleFullC` (`SIM_GPU_THERMAL_THROTTLE_START_C`, `SIM_GPU_THERMAL_THROTTLE_FULL_C`) are 0. The rules follow the CPU's ([CPU power model](CPU-Power-Model#telemetry-and-temperature)):

- As environment variables one is enough, and the other takes its former default (82 °C start, 92 °C full).
- As node class keys, a threshold the class leaves unset comes from the base profile. A class full threshold alone throttles linearly from 0 °C: an idle 30 W board at 26.5 °C has a fraction of 26.5 / 92 = 0.29 with `gpu.thermalThrottleFullC: 92`. A class start threshold alone is rejected only for a profile with GPUs, because validation checks the GPU keys only when `gpu.count` is above 0: a class whose profile ends up with GPUs, from its own `gpu.count` or from `SIM_GPU_COUNT`, makes every class in `SIM_NODE_CLASS_CONFIG` ignored. With no GPU count the start threshold is accepted and throttling stays off.

With both thresholds set, the fraction rises linearly between them and scales down the throughput a board reports (the GPU `perfMultiplier` of the telemetry response) when its cap binds. A board below its cap keeps its full throughput whatever its temperature, because the throughput model returns 1 before it applies the thermal factor. Job progress does not use the GPU fraction yet: the workload engine passes the node's CPU throttle fraction to the GPU throughput model, so GPU thresholds alone never slow a GPU job, and CPU thresholds slow the GPU jobs whose cap binds.

## The clock model of emulated nodes

An emulated node adds governor clocks to the capped board model (`gpuclock.go`). The AMD and NVIDIA lanes of the emulator keep each GPU's clock state: the compute ceiling a level, an overdrive range or an `-lgc` lock sets, the data-path level (AMD fclk, socclk and uclk, NVIDIA memory clock) and whether idle gating is off (AMD `profile_*` levels). The physics turns it into power and speed through one clock scale shared with the cap (`GPUPowerWithClock`, `GPUThroughputWithClock`, `gpuclock.go`).

The cap and the governor are two limits on one clock. The cap implies a compute clock, `(cap / P_natural)^computeGamma`; the GPU runs at the lower of that clock and the governor's, never at their product. Lowering either limit never raises the power or the throughput of any workload class.

- Below the clock the cap allows, dynamic power scales with `(f_c / f_c,max)^clockBeta`; compute-bound work runs at `f_c / f_c,max`, and memory-bound work keeps its speed above `memoryKneeFrac` of the maximum clock and slows as `(f_c / knee)^memoryKneeGamma` below it. A data path forced to its lowest level costs memory-bound work `dataPathGamma` of its speed. On NVIDIA the scale is taken against the sustained maximum, so a lock above it changes nothing.
- An idle GPU (utilization below 0.05) draws `dataPathHoldW` more while its data path is at its maximum, and `gatingOffIdleW` more with idle gating off. Under `auto` the data path rises while the GPU's own memory-active work runs and holds `autoHoldS` after it; the GPU's own work always meets it raised.
- Power is never more than the governor's clock draws without a cap, `idle + (P_natural - idle) x (f_c / f_c,max)^clockBeta`. The two exponents describe one clock when `computeGamma x clockBeta x (1 - idle / max)` is at most 1: then this bound never binds, a lock at the cap-implied clock draws the cap, and a lock above it changes nothing. Beyond that the board's cap response would draw more at a clock than the clock curve does, and this bound decides, so a cap never raises the power of a locked GPU.
- The memory share of the throughput is the lower of two limits, the capped board's memory scale and the memory knee at the governor's clock; the compute share is the run clock.
- At the maximum clock, with the data path at its maximum and gating on, power and speed are those of the capped board model above.

### Peer transfers

GPU to GPU copies of a load share each receiver's `gpus.transfer.peerLinkGBps`; the emulator's state counts the bytes each GPU received and sent. Copies from a NIC or from host memory, and copies to the host, take their demand. A family can have a receiver gate (`gpus.transfer.receiverGate`), which bounds inbound copies by the receiver's data-path state: a receiver forced to its lowest level, or idle under `auto`, lets through only a fraction of the link, in total over all its sources, whatever the sources do. It is off in every builtin profile; `hwemu.Options.ReceiverGate` (`simulator/pkg/hwemu`) can force it on or off, and `SIM_GPU_RECEIVER_GATE` selects it in the simulator.

The file states that every value in it is assumed and that its shape follows Karimi et al. Table III(a) [KARIMI-2024]: compute-bound runtime grows as the clock falls, a memory-bandwidth benchmark stays flat. The parameters, as the profiles set them (for example the `physics.gpu` keys of `nvidia-h100-nvl-8gpu.yaml`), with the range experiments should sweep before trusting the sign of an effect:

| Parameter (profile key) | Value | Source | Sweep |
|---|---|---|---|
| `physics.gpu.clockBeta` | 1.5 | assumed: "dynamic power falls faster than the compute clock, as the voltage falls with it" | 1.0 to 2.5 |
| `physics.gpu.memoryKneeFrac` | 0.65 | assumed. In [KARIMI-2024] the memory-bandwidth benchmark is flat down to 700 of 1700 MHz (0.41), the lowest clock tested | 0.4 to 0.87 |
| `physics.gpu.memoryKneeGamma` | 1.0 | assumed | |
| `physics.gpu.dataPathHoldW` | 10 W; 0 W on H100, whose HBM runs at one clock at idle | assumed | 1 to 50 W |
| `physics.gpu.gatingOffIdleW` | 20 W on AMD, 0 W on NVIDIA, where no preset turns gating off | assumed | 5 to 50 W |
| `physics.gpu.dataPathGamma` | 0.3 | assumed | |
| idle threshold, `gpuIdleUtil` (`gpuclock.go`) | utilisation 0.05 | assumed | |

## Vendor interfaces the agent uses

The commands and files of each backend, and how shared and partitioned GPUs are counted, are on [GPU sharing and backends](GPU-Sharing-and-Backends).


| Vendor | Cap | What the vendor documents |
|---|---|---|
| NVIDIA | `nvidia-smi -i <index> -pl <W>` | "Value needs to be between Min and Max Power Limit as reported by nvidia-smi. Requires root." [NV-SMI] |
| AMD | amdgpu hwmon `power1_cap`, range `power1_cap_min` to `power1_cap_max` | all three in microwatts: "minimum cap supported", "maximum cap supported", "selected power cap" [LINUX-AMDGPU] |
| Intel | i915 or xe hwmon `power1_max` or `power2_max`, top of range `power<N>_rated_max` | Level Zero Sysman reports the minimum as unknown (`sources.l0sysman`, `intel-flex-170-4gpu.yaml`) |

## What changed and by how much

`simulator/CHANGES.md`, GPU rows: "GPU cap exponents from published data", "Catalog corrections" (H100 SXM minimum 350 to 300 W, MI300X 350 to 400 W), "Artifact removals" (no deep idle of capped boards), "A GPU cap slows a job once", "Catalog facts reach the model" (GPU energy x2.07 on the reference scenario, as catalog maxima replaced the 300 W default), "An unknown GPU takes its labelled count", and the clock model rows, which move emulated nodes only.
