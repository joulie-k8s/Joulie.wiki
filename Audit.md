# Audit: unsourced values and contradictions

The working list of what the model holds without an official source, and of where the code or the docs disagree with a source. Every value a page of this wiki marks as assumed is listed here, with its symbol and file (see [Home](Home) for which code), so that a change can close it. The pages linked give the context. Issues of the milestone [Evidence-based evaluation](https://github.com/joulie-k8s/Joulie/milestone/1) would replace many of these values with measurements; the groups they cover name their issue.

## Contradictions with a source

None open in the next release. The ones `main` still has and the next release fixes are listed under "Fixed in the next release".

## Docs or code that disagree with the code

| # | One side | The other side |
|---|---|---|
| 12 | `SIM_GPU_MEMORY_GAMMA` default 1.2 (`defaultBaseModelFromEnv`, `simulator/cmd/simulator/modelresolve.go`) | 1.1 as the model's fallback (`CappedBoardGPUModel.ThroughputMultiplier`, `simulator/pkg/phys/model.go`) and 1.10 as the generator's default (`_GPU_PHYSICS_DEFAULTS`, `scripts/generate_heterogeneous_assets.py`). |
| 14 | Legacy class idle per board (`_GPU_PHYSICS`, `scripts/generate_heterogeneous_assets.py`): H100 NVL 60, H100 SXM 100, L40S 35, W7900 25 W | The emulated profiles' measured `physics.gpu.idleW`: 58.6 W (`nvidia-h100-nvl-8gpu.yaml`), 69.6 W (`nvidia-h100-sxm-4gpu.yaml`), 36.3 W (`nvidia-l40s-4gpu.yaml`), 10.8 W (`amd-radeon-pro-w7900-4gpu.yaml`), under `simulator/pkg/hwemu/profiles/`. |

## Fixed in the next release, still on main

The next release, whose model these pages describe (see [Home](Home)), fixes these; `main` at `e451eab8` still has them.

| # | Where (symbol, path) | What `main` says | What the source says |
|---|---|---|---|
| 1 | comment above `NVIDIA_H100_NVL.official.minBoardPowerW`, `pkg/hwinv/assets/hardware.yaml` | "No public minimum for the NVL; 200 W is the H100 PCIe product brief's minimum" | The H100 NVL brief PB-11773-001_v01, Table 1, gives a 200 W minimum itself [NV-H100NVL-PB]. The value is right, the comment is not. |
| 17 | `MeasuredCurveCPUModel.Power` and `ThroughputMultiplier` (`simulator/pkg/phys/model.go`), `cpuPower` (`simulator/cmd/simulator/nodephys.go`) | `main`: a capped CPU on a SPECpower curve draws the curve at load x S(f), so a power cut comes out of delivered throughput: at experiment 01's eco cap the EPYC 9655 gives throughput ratio = (power ratio)^g with g 1.4 to 2.0, and memory-bound work the same g as compute-bound | A frequency cap on seven applications on 2 to 8 nodes, Table 4 [JACKSON-2023], and a 120 W RAPL limit on one node [JELVANI-2025] give g 0.29 to 0.78; the sources do not classify these applications. On 64 nodes, node caps give HPCG 0.24 to 0.32 and HPL 1.85 to 2.52, Table 6 [PATKI-2025]. All older families (Zen 2, Cascade Lake), no clean Zen 4 or Zen 5 data. The next release reads the curve at the utilization and scales its dynamic part by `f^betaFreq`, fitted to these rows ([CPU power model](CPU-Power-Model#measured-curve-model)) |
| 2 | comment above `_GPU_PHYSICS`, `scripts/generate_heterogeneous_assets.py` | H100 NVL "~450-480W board idle / 8 GPUs", "~480W strap" | PB-11773 has 450 W, 600 W and 300 W strap modes and no idle figure [NV-H100NVL-PB]. |
| 3 | same comment, `scripts/generate_heterogeneous_assets.py` | "L40S: NVIDIA specifies 30W idle board power" | PB-11470-001_v02 gives no idle figure [NV-L40S-PB]. |
| 4 | same comment, `scripts/generate_heterogeneous_assets.py` | "MI300X: AMD datasheet shows 700-750W TBP" | The data sheet gives 750 W [AMD-MI300X-DS]. |
| 5 | same comment, `scripts/generate_heterogeneous_assets.py` | "Characterizing Power Management Opportunities on DGX H100 (NeurIPS'23 Systems Workshop): H100 compute throughput drops ~30% at 80% power cap" | The paper is Patel et al., "Characterizing Power Management Opportunities for LLMs in the Cloud", ASPLOS 2024; it measures DGX A100 servers, mentions H100 only as future hardware, and the figure was not found in it [PATEL-2024]. |
| 6 | `gpu_min_cap_watts` of the MI300X row (and of the H100 SXM row, 350 W against the catalog's 300 W), `experiments/02-heterogeneous-benchmark/configs/cluster-nodes.yaml` | 350 W, which as a class key overrides the catalog's 400 W | MI300X limits below 400 W "were not reliably enforced and the GPUs drew more power than configured" [MAYR-2026]. The same file sets the H100 SXM minimum at 350 W (`gpu_min_cap_watts`) against the catalog's 300 W. `simulator/CHANGES.md`, row "Standalone runs hwemu profiles", says "the inventories' GPU cap ranges equal the catalog's", which these two lines contradict. |
| 7 | website `docs/hardware/hardware-modeling.md`, reference R11 | Xeon Gold 6530 at ARK SKU 236251 | That URL redirects to Intel's 404 page; the product is SKU 237249 [INTEL-6530]. |
| 8 | website `docs/hardware/hardware-modeling.md`, reference R27 | `https://docs.nvidia.com/deploy/nvml-api/group__nvmlDeviceQueries.html` | Returns 404; the page is under `/deploy/nvml-api/api/` [NVML]. |

| # | One side, on `main` | The other side |
|---|---|---|
| 13 | `SocketCapMinFractionOfTDP = 0.55` (`pkg/hwinv/catalog.go`) | `computeAbsoluteCPUCap` repeats `0.55` as a literal (`cmd/controller-manager/main.go`). |
| 15 | Fallback per-socket TDP of a CPU missing from the catalog (the value stays assumed, see below): on `main` the block comment says "a conservative 10W/core heuristic" (`enrichHardwareFromCatalog`, `cmd/controller-manager/twinstate.go`) | The code computes `coresPerSocket * 5.0`, with the inline comment `// ~5W/core TDP` (the same on `main`); neither figure has a source. |
| 9 | Website hardware page: SPECpower curves "are interpolated with a monotone spline" | Linear interpolation (`interpolateCurve`, `simulator/pkg/phys/model.go`). |
| 10 | Website hardware page: GPU natural power `idle + dyn x util` (compute) and `idle + dyn x 0.65 x sqrt(util)` (memory) | `idle + dyn x u^1.02` and `idle + dyn x (0.35 sqrt(u) + 0.30 u)` (`naturalPower`, `simulator/pkg/phys/model.go`). |
| 11 | Catalog `proxyFrom` entries (9534, 9375F, Xeon Gold 6530) read as proxy curves | No proxy curve is built; `proxyFrom` is a telemetry label (`applyCatalogModelDefaults`, `simulator/cmd/simulator/modelresolve.go`). `XEON_GEN5_GENERIC` is not a catalog entry. |
| 16 | The installers of experiments 02 and 03 (`03_install_components.sh`) default `GENERATED_CLASSES` to `experiments/kwok-cluster/manifests/10-node-classes.yaml`, the H100 NVL row alone; `30_run_overnight.sh` passes the experiment's generated classes, `20_run_benchmark.sh` and `05_sweep.py` do not | The 02 README's per-family table: in Kubernetes mode the H100 SXM, L40S, MI300X and W7900 ran with `computeGamma` 1, `memoryEpsilon` 0.2, `memoryGamma` 1.2 and 30 W idle per GPU, the simulator defaults (`sim_debug_nodes.json` of a 2026-10-27 run started with `20_run_benchmark.sh`); which launcher produced the published 02 and 03 runs on `main` is not recorded; experiment 01 passes it |

## Measured curves whose tuning differs from a default node

Not contradictions, but the curves describe tuned servers ([Hardware catalog](Hardware-Catalog#measured-node-curves-specpower_ssj2008)): result 01457 (EPYC 9655) capped boost at 2750 MHz against a 4.5 GHz part, result 01522 (EPYC 9965) capped the CPU at 2300 MHz against a 3.7 GHz boost, and result 01203 (EPYC 9654) ran BIOS Efficiency Mode and `ondemand` with `up_threshold` 98 [SPEC-01203] [SPEC-01457] [SPEC-01522].

## Values without an official source

Grouped by page. In this section `modelresolve.go` and `nodephys.go` are under `simulator/cmd/simulator/`, `model.go`, `cpu.go`, `governor.go` and `gpuclock.go` under `simulator/pkg/phys/`, and `main.go` under `simulator/cmd/workloadgen/` unless the path says otherwise.

**Hardware catalog** ([page](Hardware-Catalog))

- `NVIDIA_L40S.official.minBoardPowerW` 200 W (`pkg/hwinv/assets/hardware.yaml`): the brief says "TBD".
- `AMD_RADEON_PRO_W7900.official.minBoardPowerW` 200 W (`pkg/hwinv/assets/hardware.yaml`).
- Minimum of half the maximum for a GPU without `minBoardPowerW`, so 75, 150 and 300 W on the Intel boards (`applyCatalogModelDefaults`, `modelresolve.go`).
- `node2S` scaling by sockets/2 (`applyCatalogModelDefaults`, `modelresolve.go`).
- Peak of sockets x TDP for a CPU without a curve (`applyCatalogModelDefaults`, `modelresolve.go`).

**CPU power model** ([page](CPU-Power-Model)); defaults in `defaultBaseModelFromEnv` (`modelresolve.go`) and the constants block (`modelresolve.go`). Measuring caps on real nodes is [#106](https://github.com/joulie-k8s/Joulie/issues/106), node power against utilization [#108](https://github.com/joulie-k8s/Joulie/issues/108).

- `SocketCapMinFractionOfTDP` 0.55 (`pkg/hwinv/catalog.go`). AMD publication 58002 says only that the package power limit may be set "lower than the TDP minimum" [AMD-58002].
- `SIM_BASE_IDLE_W` 80 W; `defaultPMaxW` 420 W; `defaultCPUSocketCapMaxW` 400 W.
- `SIM_ALPHA_UTIL` 1.15. (`SIM_BETA_FREQ` is fitted to published caps on other CPUs, [CPU power model](CPU-Power-Model#measured-curve-model); for the modelled CPUs themselves it remains an assumption.)
- `SIM_F_MIN_MHZ` 1200 and `SIM_F_MAX_MHZ` 3200 MHz; `SIM_CPU_LOWEST_NONLINEAR_FREQ_MHZ` 1800 MHz.
- `SIM_RAPL_HEADROOM_W` 5 W.
- `SIM_DVFS_RAMP_MS` 500 ms and its 50 ms floor (`stepNodeOnce`, `nodephys.go`); `SIM_CPU_CAP_APPLY_TAU_MS` 250 ms; `SIM_CPU_TELEMETRY_WINDOW_MS` 250 ms.
- `SIM_CPU_AMBIENT_TEMP_C` 24 °C, `SIM_CPU_THERMAL_TAU_MS` 4000 ms, `SIM_CPU_WATTS_PER_DELTA_C` 8 W/°C.
- `SIM_CPU_SOCKETS` 2.
- Reading the SPECpower curve at delivered throughput to model power at reduced frequency (`MeasuredCurveCPUModel.Power`, `model.go`).
- Activity factor 0.30 and 0.45 with its clamp at 0.35 (`analyticActivity`, `cpu.go`); thermal power cut 0.35 (`AnalyticCPUModel.Power`, `cpu.go`).
- Throughput coefficients 0.12, 0.45, 0.05 (`MeasuredCurveCPUModel.ThroughputMultiplier`, `model.go`); class weights and the 0.55 blend (`cpuBoundnessWeights`, `model.go`); knee fallback 0.7 (`cpuKneeFromModel`, `nodephys.go`); minimum frequency scale fallback 0.35 (`minFreqScale`, `nodephys.go`).
- 20 W power floor before the cap solve (`cpuPower`, `nodephys.go`).
- One time constant standing for the RAPL window, and caps met by lowering frequency (`stepNodeOnce`, `nodephys.go`; `cpuPower`, `nodephys.go`).
- A continuous frequency scale for `intel_pstate` and `amd-pstate` nodes (`stepNodeOnce`, `nodephys.go`).

**GPU power model** ([page](GPU-Power-Model)); defaults in `defaultBaseModelFromEnv` (`modelresolve.go`). Measuring caps on real nodes is [#106](https://github.com/joulie-k8s/Joulie/issues/106), board power against utilization [#108](https://github.com/joulie-k8s/Joulie/issues/108).

- `defaultGPUMaxWattsPerGPU` 300 W (`modelresolve.go`).
- `defaultGPUMinCapWattsPerGPU` 80 W (`modelresolve.go`), and the half-maximum fallback above.
- `SIM_GPU_IDLE_WATTS_PER_GPU` 30 W.
- `SIM_GPU_COMPUTE_GAMMA` 1.0, `SIM_GPU_MEMORY_EPSILON` 0.2, `SIM_GPU_MEMORY_GAMMA` 1.2, and the model's own fallbacks 1.0, 0.2 and 1.1 (`CappedBoardGPUModel.ThroughputMultiplier`, `model.go`).
- `SIM_GPU_CAP_APPLY_TAU_MS` 150 ms; 350 ms for the MI300X, a value inside the "hundreds of milliseconds" of [JIANG-2026] (`stepNodeOnce`, `nodephys.go`).
- The 1 s telemetry window on AMD and Intel boards (`SIM_GPU_TELEMETRY_WINDOW_MS`); NVML documents it for NVIDIA only.
- `SIM_GPU_AMBIENT_TEMP_C` 24 °C, `SIM_GPU_THERMAL_TAU_MS` 2500 ms, `SIM_GPU_WATTS_PER_DELTA_C` 12 W/°C.
- Natural power shape: exponent 1.02, 0.35 and 0.30 (`naturalPower`, `model.go`); class weights, feed 0.10, blend 0.60 / 0.40 (`gpuBoundnessWeights`, `model.go`).
- Spreading the node's GPU utilisation over `ceil(u x n)` boards (`gpuDevicePowers`, `nodephys.go`).
- The MI300X's `idleWattsPerGpu` (the others are site measurements, not published sources); every family's `memoryGamma`; the W7900's `computeGamma` and the AMD families' `memoryEpsilon`, which take the defaults 1.0 and 0.20; the defaults 30, 1.0, 0.20, 1.10 themselves (`_GPU_PHYSICS`, `_GPU_PHYSICS_DEFAULTS`, `scripts/generate_heterogeneous_assets.py`). The H100, L40S and MI300X `computeGamma` and the NVIDIA `memoryEpsilon` are fitted to published data ([GPU power model](GPU-Power-Model#per-family-parameters)).
- Clock model: `physics.gpu.clockBeta` 1.5, `memoryKneeFrac` 0.65, `memoryKneeGamma` 1.0, `dataPathHoldW` 10 W (0 W on H100), `gatingOffIdleW` 20 W on AMD (0 W on NVIDIA), `dataPathGamma` 0.3 (for example the `physics.gpu` keys of `simulator/pkg/hwemu/profiles/nvidia-h100-nvl-8gpu.yaml`); idle threshold 0.05 (`gpuIdleUtil`, `gpuclock.go`).

**Governors** ([page](Governors)). Characterising governors on real nodes is [#106](https://github.com/joulie-k8s/Joulie/issues/106), eco defaults from measured data [#116](https://github.com/joulie-k8s/Joulie/issues/116).

- `DefaultCeilingPctOfMax` 80 % (`pkg/governor/types.go`), from a simulated sweep.
- `defaultDBSSamplingUS` 2000 µs (`governor.go`).
- `rate_limit_us` replaced by a one-step lag (`schedutilKHz`, `governor.go`).
- The HWP and `amd-pstate-epp` powersave shape (`hwpPowersaveKHz`, `governor.go`) and `DefaultEPPGain` 1.0, `DefaultEPPCeilingDrop` 0.2 (`governor.go`); the "published full-load benchmarks" of the comment (`governor.go`) are not named.
- Blackwell mapped like Hopper (`chooseNvidia`, `pkg/governor/nvidia.go`).
- Package idle 40 W of the 2x Xeon 8260 emulated profile (`physics.cpu.idlePkgW`, `simulator/pkg/hwemu/profiles/intel-xeon-2s-rapl.yaml`, marked "assumed:no public package idle figure"); its 165 W peak (`physics.cpu.maxPkgW`) is the ARK TDP [INTEL-8260].

**Workload generation** ([page](Workload-Generation)). Workloads from historical datacentre traces are [#109](https://github.com/joulie-k8s/Joulie/issues/109), [#110](https://github.com/joulie-k8s/Joulie/issues/110) and [#111](https://github.com/joulie-k8s/Joulie/issues/111).

- Hourly arrival multipliers (`hourlyArrivalMultiplier`, `main.go`), the 0.05 floor (`nextArrivalOffset`, `main.go`), burst hours and probability, multiplier 2.0 and `burst-mean-jobs` 8 (`isBurstHour`, `main.go`; flags, `parseFlags`, `main.go`), dip hours, probability 0.30 and multiplier 0.08 (`isDipHour`, `main.go`). Only the daily shape follows [HELIOS-SC21].
- Family shares (`sampleWorkloadType`, `main.go`) and classes (`classesForType`, `main.go`).
- `--perf-ratio` 0.30 and `--compute-bound-perf-boost` 3.5 (`sampleIntentClass`, `main.go`).
- GPU count distribution 0.80, 0.10, 0.07, 0.03 (`sampleTotalGPUs`, `main.go`).
- Every duration median but 206 s, every sigma and clamp, and applying 206 s to `debug_eval` alone (`sampleDurationSec`, `main.go`).
- The 2-GPU utilisation 0.50 (`gpuUtilMeanBySize`, `main.go`), the per-family offsets and the spread 0.12 or 0.16 (`sampleSharedProfile`, `main.go`).
- CPU utilisation ranges (`sampleSharedProfile`, `main.go`), memory intensity (`sampleMemoryIntensity`, `main.go`), IO intensity (`sampleIOIntensity`, `main.go`), CPU feed intensity (`sampleCPUFeedIntensity`, `main.go`).
- Pod layout, HPO trial counts and v2 role shares (`buildPodsForWorkload`, `main.go`; `sampleHPOTrialCount`, `main.go`).
- CPU and memory requests (`sampleCPUPerGPU`, `main.go`; `sampleMemoryPerGPU`, `main.go`).
- The whole diurnal mode (`diurnalRecords`, `main.go`).

**Simulator time and work** ([page](Simulator-Time-and-Work)). Per-device speed for CPUs and GPUs is [#107](https://github.com/joulie-k8s/Joulie/issues/107).

- Rate coefficients 0.60, 0.25, 0.15 (`cpuThrottleFactor`, `simulator/pkg/workload/rates.go`) and the 0.1 GPU floor (`Rates`, `simulator/pkg/workload/rates.go`).
- Prefill without queueing (`shape_trace`, `experiments/02-heterogeneous-benchmark/scripts/05_sweep.py`).
- `gpu_util_scale` 1.45 (`workload.gpu_util_scale`, `experiments/02-heterogeneous-benchmark/configs/benchmark-40n.yaml`), a sizing choice.

**Cooling and PUE** ([page](Cooling-and-PUE))

- Cooling stress constants 20 °C, 0.02 per °C, 0.5 floor (`computeCoolingStress`, `pkg/controller/twin/twin.go`).
- Estimated PUE bounds 1.05 and 1.40 (`EstimatedPUE` in `Compute`, `pkg/controller/twin/twin.go`).
- Reference rack of 50 kW (`referenceRackCapacityW` in `computePSUStress`, `pkg/controller/twin/twin.go`).
- Simulated ambient 20 °C, 5 °C, 24 h (`facilityBaseAmbientTempC` and the next two fields, `simulator/cmd/simulator/main.go`) and the experiments' 22 °C, 8 °C, 600 s (`SIM_FACILITY_AMBIENT_BASE_C` and the next two variables, `experiments/02-heterogeneous-benchmark/scripts/03_install_components.sh`); test signals, not weather data.
- Every constant of the parametric cooling models (`AirCooledCRAH`, `HotColdAisle`, `DirectLiquidCooling`, `ImmersionCooling`, `FreeCooling`, `examples/06-cooling-pue/02_apply_cooling_models.py`).

**PSU efficiency** ([page](PSU-Efficiency)): no value of the code; the page holds only program requirements.
