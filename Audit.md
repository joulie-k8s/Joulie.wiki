# Audit: unsourced values and contradictions

The working list of what the model holds without an official source, and of where the code or the docs disagree with a source. Every value a page of this wiki marks as assumed is listed here, with its symbol and file (see [Home](Home) for which code), so that a change can close it. The pages linked give the context. Issues of the milestone [Evidence-based evaluation](https://github.com/joulie-k8s/Joulie/milestone/1) would replace many of these values with measurements; the groups they cover name their issue.

## Contradictions with a source

None open.

## Docs or code that disagree with the code

| # | One side | The other side |
|---|---|---|
| 12 | `SIM_GPU_MEMORY_GAMMA` default 1.2 (`defaultBaseModelFromEnv`, `simulator/cmd/simulator/modelresolve.go`) | 1.1 as the model's fallback (`CappedBoardGPUModel.ThroughputMultiplier`, `simulator/pkg/phys/model.go`) and 1.10 as the generator's default (`_GPU_PHYSICS_DEFAULTS`, `scripts/generate_heterogeneous_assets.py`). |
| 14 | The example classes the simulator README points to (`simulator/config/node-classes.yaml`): L40S 30 W and W7900 25 W idle per board (`idleWattsPerGpu`) | The emulated profiles' measured `physics.gpu.idleW`: 36.3 W (`nvidia-l40s-4gpu.yaml`) and 10.8 W (`amd-radeon-pro-w7900-4gpu.yaml`), under `simulator/pkg/hwemu/profiles/`, which the generated classes take (`_GPU_PHYSICS`, `scripts/generate_heterogeneous_assets.py`). |
| 18 | The website's hardware page named FinGraV among the studies behind its telemetry caveats | It gave no reference or link for it, and no source of [Sources](Sources) is FinGraV ([Hardware model limitations](Hardware-Model-Limitations#known-caveats)). |
| 21 | The `/debug/scoring` example on the website's [Scheduler Extender](https://joulie-k8s.github.io/Joulie/main/docs/architecture/scheduler/) page shows the coefficients `cpuUtilCoeff` 0.8, `gpuUtilCoeffStandard` 0.6 and `gpuUtilCoeffPerformance` 0.9 | `DefaultCoefficients` (`pkg/scheduler/powerest/types.go`) sets 0.7, 0.65 and 0.85 ([Scheduler scoring](Scheduler-Scoring#marginal-power-estimation)) |

## Fixed in v0.3.0-rc0

[PR #105](https://github.com/joulie-k8s/Joulie/pull/105), released in v0.3.0-rc0, fixed items 1 to 11, 13 and 15 to 17 of this list, and the class idle values of item 14 in `_GPU_PHYSICS`; [the page before that release](https://github.com/joulie-k8s/Joulie/wiki/Audit/c0b12b0c26e0c28e0af66b9fae2aa178533c2880) keeps their text.

## Fixed when the website's pages moved here

Items found when the website's pages moved here, fixed in the text:

- 19: the page said the simulator models "optional quantization when the runtime actually exposes a table" for Intel CPUs. No modelled node quantises its frequency; the scale is continuous (`stepNodeOnce`, `simulator/cmd/simulator/nodephys.go`; [CPU power model](CPU-Power-Model#intel-and-amd-frequency-control)).
- 20: the page and [CPU power model](CPU-Power-Model#where-the-numbers-come-from) said "five" facts follow the class, variable, catalog, constant precedence, with four in the table. `applyCatalogModelDefaults` (`simulator/cmd/simulator/modelresolve.go`) fills four through `catalogFills`: the CPU socket cap maximum, the analytic peak, and the GPU maximum and minimum per board.
- 22: the website's CRD and Policy Model page listed `TELEMETRY_GPU_SOURCE`, which no code reads. It is gone from the docs and from this wiki.
- 23: the website's Energy-Aware Scheduling page gave the trend bonus as up to 10 points either way; `scoreNode` (`cmd/scheduler/main.go`) clamps it to 25 ([Scheduler scoring](Scheduler-Scoring#scoring-formula)).
- 24: the same page described PUE-weighted scoring and said PSU stress penalizes nodes; `scoreNode` reads neither the estimated PUE nor PSU stress ([Scheduler scoring](Scheduler-Scoring#pue-and-facility-signals)).
- 25: [PSU efficiency](PSU-Efficiency) said a node's wall power is never read; with `NODE_POWER_SCOPE=host` the controller manager reads the `hw.host.*` metrics ([Digital twin model](Digital-Twin-Model#the-measured-power)).
- 26: the website's Digital Twin page said PSU stress is 0 by default because both of its inputs come from the facility metrics poller; with `joulie.io/rack` labels the twin sums the estimated node power of the rack without the poller (`cmd/controller-manager/twinstate.go`; [Digital twin model](Digital-Twin-Model#psu-stress)).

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
- `physics.cpu.idleGovernorDeltaW` 0 W, `physics.cpu.eppGain` 1.0 and `physics.cpu.eppCeilingDrop` 0.2 in the emulated profiles, and `freqRampMS` 500 ms, which sets how much a demand-driven preset lengthens a burst ([Governor exploration](Governor-Exploration)).
- The MI300X profile's lowest cap, `minW` 0 W (`simulator/pkg/hwemu/profiles/amd-instinct-mi300x-8gpu.yaml`, marked "assumed:by analogy with amdsmidoc MI300A example").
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

**Scheduler scoring** ([page](Scheduler-Scoring))

- The score weights 0.7 (headroom) and 0.15 (cooling stress), the trend scales 6.0 and 2.0, the 500 W/min cluster burst threshold, and the bonus sizes (`scoreNode`, `cmd/scheduler/main.go`).
- The marginal power coefficients `CPUUtilCoeff` 0.7, `GPUUtilCoeffStandard` 0.65 and `GPUUtilCoeffPerformance` 0.85, and the fallbacks of 3.5 W per core and 350 W (NVIDIA), 400 W (AMD) or 350 W (other) per GPU (`DefaultCoefficients`, `pkg/scheduler/powerest/types.go`).

**Digital twin model** ([page](Digital-Twin-Model)): the reference rack of 50 kW, listed under Cooling and PUE above.
