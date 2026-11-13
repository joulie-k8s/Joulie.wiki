# CPU power model

How the simulator turns a node's CPU utilisation, frequency and cap into package power and job speed, for a modelled node (standalone mode, and Kubernetes mode outside emulate mode). Emulated nodes run the governor physics of [Governors](Governors) on top of the same power functions. Each value says where the code sets it and what source supports it; a value with no source says so.

Measuring caps on real nodes ([#106](https://github.com/joulie-k8s/Joulie/issues/106)) and node power against utilization ([#108](https://github.com/joulie-k8s/Joulie/issues/108)) would replace these assumptions with measurements.

Code references name the symbol first, then its file (see [Home](Home) for which code). `modelresolve.go` is `simulator/cmd/simulator/modelresolve.go` and `nodephys.go` is `simulator/cmd/simulator/nodephys.go` throughout.

## Where the numbers come from

Five facts follow a fixed precedence: node class key, else environment variable, else the catalog entry the node matches, else a built-in constant (`applyCatalogModelDefaults`, `modelresolve.go`). For the first four a value of 0 or less counts as unset (`catalogFills`); a window of 0 is an instantaneous reading:

| Fact (class key) | Variable | From the catalog | Constant |
|---|---|---|---|
| GPU maximum per board (`gpu.maxWattsPerGpu`) | `SIM_GPU_MAX_WATTS_PER_GPU` | `maxBoardPowerW` | 300 W |
| GPU minimum cap per board (`gpu.minCapWattsPerGpu`) | `SIM_GPU_MIN_CAP_WATTS_PER_GPU` | `minBoardPowerW`, else half the maximum | 80 W |
| CPU socket cap maximum (`cpuSocketCapMaxW`) | `SIM_CPU_SOCKET_CAP_MAX_W` | `tdpW` | 400 W |
| Peak CPU power of the analytic model (`pMaxW`) | `SIM_P_MAX_W` | sockets x `tdpW`, for a CPU without a measured curve | 420 W |
| GPU telemetry window (`gpu.telemetryWindowMs`) | `SIM_GPU_TELEMETRY_WINDOW_MS` | `powerWindowMs`, where the entry has one | 1000 ms |

A GPU minimum above a maximum set by a class or a variable is lowered to that maximum, with a warning (`capMinAtMax` and `orderCapRanges`, `modelresolve.go`). The agent reads the catalog's CPU socket range itself (`hwinv.CPUOfficialSpec.SocketCapRangeW`, `pkg/hwinv/catalog.go`), so a pool agent capping a simulated node over HTTP asks for caps inside the range the node is modelled with; a class or a variable that changes the range is not seen by the agent. A curve from a node class is used as given; a catalog `node2S` curve is scaled by sockets/2 on another socket count ([Hardware catalog](Hardware-Catalog#measured-node-curves-specpower_ssj2008)).

The CPU defaults are set in `defaultBaseModelFromEnv` (`modelresolve.go`):

| Parameter | Variable | Default | Source |
|---|---|---|---|
| Idle CPU power of the analytic model | `SIM_BASE_IDLE_W` | 80 W | assumed, no published source |
| Peak CPU power of the analytic model | `SIM_P_MAX_W`, constant `defaultPMaxW` | sockets x catalog TDP, else 420 W | sockets x TDP assumes a package draws its TDP at full load; no source states that. 420 W is assumed |
| Socket cap maximum | `SIM_CPU_SOCKET_CAP_MAX_W`, constant `defaultCPUSocketCapMaxW` | catalog TDP, else 400 W | TDP: vendor; 400 W assumed |
| Utilisation exponent | `SIM_ALPHA_UTIL` | 1.15 | assumed |
| Frequency exponent | `SIM_BETA_FREQ` | 1.43, on the analytic model and on a curve | fitted to published caps (Measured curve model below); 1.35 before v0.3.0, assumed |
| Minimum and maximum frequency | `SIM_F_MIN_MHZ`, `SIM_F_MAX_MHZ` | 1200, 3200 MHz | assumed; not taken from any catalog CPU |
| Lowest non-linear frequency (the knee) | `SIM_CPU_LOWEST_NONLINEAR_FREQ_MHZ` | 1800 MHz | the concept is the kernel's `lowest_nonlinear_perf` [LINUX-AMD-PSTATE]; the value is assumed |
| Cap below which a cap is refused | `SIM_RAPL_CAP_MIN_W` | 0 W | no vendor publishes a minimum package power limit (see below) |
| Highest accepted cap | `SIM_RAPL_CAP_MAX_W` | 5000 W | a sentinel, not a hardware value |
| Default cap | `SIM_DEFAULT_CAP_W` | 5000 W | a sentinel: no cap binds |
| Headroom above the cap | `SIM_RAPL_HEADROOM_W` | 5 W | assumed |
| Frequency ramp time constant | `SIM_DVFS_RAMP_MS` | 500 ms, at least 50 ms (`stepNodeOnce`, `nodephys.go`) | assumed |
| Cap settling time constant | `SIM_CPU_CAP_APPLY_TAU_MS` | 250 ms | assumed |
| Telemetry averaging window | `SIM_CPU_TELEMETRY_WINDOW_MS` | 250 ms | assumed |
| Ambient, thermal time constant, watts per degree | `SIM_CPU_AMBIENT_TEMP_C`, `SIM_CPU_THERMAL_TAU_MS`, `SIM_CPU_WATTS_PER_DELTA_C` | 24 °C, 4000 ms, 8 W/°C | assumed |
| Sockets | `SIM_CPU_SOCKETS` | 2 | assumed for a node without `joulie.io/hw.cpu-sockets` |

A node whose CPU has a `node2S` curve in the catalog runs that curve instead of the analytic model ([Hardware catalog](Hardware-Catalog#measured-node-curves-specpower_ssj2008)).

## Measured curve model

`MeasuredCurveCPUModel.Power` (`simulator/pkg/phys/model.go`) reads the SPECpower curve of the node at the utilization and scales its dynamic part with the frequency scale `f`, as the analytic model does:

```text
P = curve(0) + (curve(100 x util) - curve(0)) x f^betaFreq
```

multiplied by `1 - 0.35 x thermalThrottle` when thermal throttling is on. `curve` interpolates the 11 points of the curve **linearly** between neighbours (`interpolateCurve`), so it stays monotonic. The jobs run at the throughput multiplier `S(f, class)` below; memory and IO intensity act through `S` only, not through power.

SPECpower gives power against load at full frequency, not at reduced frequency, so the frequency law is a model. `betaFreq` (`SIM_BETA_FREQ`, 1.43) is fitted to published caps on servers, and `TestBetaFreqFit` (`simulator/cmd/simulator/cpufit_test.go`) refits it from the committed rows and job mix:

- **Rows.** A published pair enters when one setting (a frequency or a power limit) changes for the same application on the same nodes, the source gives the throughput ratio and the drawn power ratio, and the job spans at most 8 nodes. In: seven applications at 2.0 GHz against 2.25 GHz with turbo on 2 to 8 ARCHER2 nodes, Table 4 [JACKSON-2023], and 638.imagick_s at a 120 W RAPL limit against 150 W on one Xeon Gold 6242 [JELVANI-2025]. Out: HPL and HPCG under node caps on 64 Hawk nodes, Table 6 [PATKI-2025], which cost more (`g` 1.85 to 2.52 on HPL), an effect of jobs that span nodes, which the simulator does not model, and a SPEC CPU2017 pair on the EPYC 9965 whose runs differ in several settings. The 8-node threshold is a judgment: the simulator has no synchronization across nodes, which would equally rule out the 2 to 8 node runs; on one node only, imagick alone remains and `betaFreq` is 1.50.
- **Target.** The median `g = ln(throughput ratio) / ln(power ratio)` of the rows in, 0.48; they span 0.29 to 0.78. No source classifies these applications, so the target applies to experiment 01's job mix, not to a class.
- **Fit.** Over experiment 01's jobs on seeds 3 and 4, which its sweep does not measure (`testdata/exp01-cpu-jobmix.json`, regenerated by `pool_load.py --jobmix`), at its eco cap (60 % of sockets x TDP), each of its node types (20 x EPYC 9655 and 10 x 9965 on curves, 10 x 9375F on the analytic model) at full load solves its frequency (`cpuPower`), and each job runs at the throughput of its class and intensities; `betaFreq` is the value whose mean `g`, weighted by the jobs' CPU units and the nodes, equals 0.48. The band 0.29 to 0.78 is `betaFreq` 2.45 to 0.86. At 1.43 the `cpu_analytics` jobs give `g` 0.59 and the memory-intensive `cpu_preprocess` jobs 0.22.
- **Assumptions.** `g` carries across hardware: ARCHER2's idle nodes draw "around 50% of power of a fully loaded compute node" [JACKSON-2023], against 17 % on the 9655 curve, so a frequency cut saves a smaller share of power there and its `g` leans higher than the 9655's would. The rows are Zen 2 and Cascade Lake; no clean pair exists for Zen 4, Zen 5 or recent Xeons. The cap binds on the curve's whole-server power, where a real package limit leaves the rest of the server out.
- **Consequence.** Every value in the band gives each of experiment 01's workload types a mean `g` below 1, so a CPU cap saving energy per job on average is an input of the model, not a finding of the experiments. Single jobs can exceed 1 at the low end: at `betaFreq` 0.86 the most compute-bound `cpu_analytics` jobs reach about 1.1.

Before v0.3.0, power was the curve at `100 x util x S(f, class)`: every watt a cap saved came out of delivered throughput, and on the EPYC 9655 at experiment 01's cap `g` was 1.4 to 2.0 for every class ([PR #105](https://github.com/joulie-k8s/Joulie/pull/105)).

## Analytic model

A CPU without a curve runs `AnalyticCPUModel.Power` (`simulator/pkg/phys/cpu.go`):

```text
P = idle + (max - idle) x (util x a)^alphaUtil x f^betaFreq
a = clamp(1 - 0.30 x memoryIntensity - 0.45 x ioIntensity, 0.35, 1)
```

with `a` from `analyticActivity` (`simulator/pkg/phys/cpu.go`), multiplied by `1 - 0.35 x thermalThrottle` when thermal throttling is on (`AnalyticCPUModel.Power`, `simulator/pkg/phys/cpu.go`). The coefficients 0.30, 0.45, 0.35 and the clamp at 0.35 are assumed. The shape, a power law in utilisation and in frequency, has no cited source in the code; `hwcalib fit` fits `maxPkgW`, `alphaUtil` and `betaFreq` of an emulated profile from a sweep of a real node (website page "Calibration"), which is the way to replace the defaults.

A catalog CPU with a `proxyFrom` family and no curve of its own runs this model with a peak of sockets x TDP: two EPYC 9534 sockets peak at 560 W, where the default is 420 W.

Power never depends on whether Joulie manages the node: at the same utilization and frequency, a node with a throttle target draws what a node without one draws, idle included. An earlier cut of idle power on nodes with a throttle target was removed as an artifact (`simulator/CHANGES.md`, row "Artifact removals").

## Throughput multiplier and the knee

Both models use one throughput multiplier `S(f, class)` (`MeasuredCurveCPUModel.ThroughputMultiplier`, `simulator/pkg/phys/model.go`), with `f` the frequency scale in [0, 1]:

```text
compute = f
memory  = 1 - 0.12 (1 - f)                                         for f >= knee
        = 1 - 0.12 (1 - knee) - 0.45 (knee - f) / max(0.1, knee)    below it
io      = 1 - 0.05 (1 - f)
S = w_c x compute + w_m x memory + w_i x io, times (1 - thermalThrottle)
```

The class weights (`cpuBoundnessWeights`, `simulator/pkg/phys/model.go`) start from:

| Class | compute | memory | io |
|---|---|---|---|
| `cpu.compute_bound` | 0.75 | 0.20 | 0.05 |
| `cpu.memory_bound` | 0.20 | 0.75 | 0.05 |
| `cpu.io_bound` | 0.10 | 0.10 | 0.80 |
| `cpu.mixed` and anything else | 0.45 | 0.35 | 0.20 |

and are blended 0.55 to 0.45 with the job's memory and IO intensity, then normalised. The knee is `lowest nonlinear frequency / maximum frequency` (`cpuKneeFromModel`, `nodephys.go`), 1800 / 3200 = 0.5625 with the defaults, 0.7 when either is unset.

The kernel defines the lowest non-linear performance level as "the lowest performance level at which nonlinear power savings are achieved" [LINUX-AMD-PSTATE]; using it as the point below which memory-bound work starts to slow is a modelling choice. Every coefficient above (0.12, 0.45, 0.05, the weights, the 0.55 blend, the 0.7 fallback) is assumed: no measurement in the repository or in a cited paper gives them.

## Cap enforcement

Each physics substep (`stepNodeOnce`, `nodephys.go`) runs, in order, the frequency ramp, the CPU cap lag, the GPU cap lag ([GPU power model](GPU-Power-Model#cap-settling)), the CPU power with the frequency solved down to the cap, the CPU temperature, the GPU power and temperature, the telemetry averages and the energy. The CPU steps:

1. **Frequency ramp** toward `1 - throttlePct/100`, a first-order lag with time constant `SIM_DVFS_RAMP_MS`, never below the minimum scale `fMin / fMax` (1200 / 3200 = 0.375 by default, 0.35, assumed, if either is unset; `stepNodeOnce`, `nodephys.go`; `minFreqScale`, `nodephys.go`).
2. **Cap lag**: the applied cap moves toward the requested cap with time constant `SIM_CPU_CAP_APPLY_TAU_MS` (`stepNodeOnce`, `nodephys.go`). The node cap is spread evenly over the sockets, each at most the socket cap maximum (`stepNodeOnce`, `nodephys.go`).
3. **Cap solve** (`cpuPower`, `nodephys.go`): if the natural power at the current frequency exceeds the cap, the frequency is lowered to the scale that meets it, in closed form on the analytic model (`solveFreqScaleForCap`, `simulator/pkg/phys/cpu.go`), by 22 bisection steps on a curve (`SolveFreqScaleForCap`, `simulator/pkg/phys/cpu.go`). The node is marked cap-saturated when even the minimum scale draws more than the cap.
4. The reported power is `min(P, max(cap + headroom, P at the minimum scale))`: a cap below what the CPU draws at its lowest frequency cannot pull it lower, so a saturated node reports and books what it draws there (`cpuPower`, `nodephys.go`). With the analytic defaults (80 W idle, 420 W maximum, minimum frequency ratio 1200/3200), utilization 1 under a 100 W cap reports 170.5 W, not 105 W. A measured curve floors the same way, at its own power at the minimum frequency.

Every lag is one clamped Euler step per substep, `x + (target - x) x min(1, h / tau)` (`FirstOrderToward`, `simulator/pkg/phys/cpu.go`), with substeps of at most 100 ms in Kubernetes mode (`physMaxSubstep`, `nodephys.go`). The power is floored at 20 W before the cap solve (`cpuPower`, `nodephys.go`); the 20 W is assumed.

The Linux powercap documentation describes RAPL as allowing "one or multiple constraints like short term, long term and peak power, with different time windows", each power limit being "applicable for the time window specified by" `constraint_X_time_window_us` [LINUX-POWERCAP]. The model's single time constant stands for that window and for the firmware loop behind it; the 250 ms is not a RAPL time window from any datasheet, and meeting the limit by lowering frequency is the model's assumption, not a statement of that document.

### Register fields of the emulated RAPL limits

An emulated node keeps a limit in a register field of the width Linux uses, so a value past the field wraps as on hardware. The widths come from the Linux driver, `drivers/powercap/intel_rapl_common.c` at v6.12 [LINUX-RAPL-SRC]:

| Limit | Kernel mask | Bits |
|---|---|---|
| PL1, PL2 (package MSR) | `POWER_LIMIT1_MASK`, `POWER_LIMIT2_MASK` = `0x7FFF`  | 15 |
| PL4 | `POWER_LIMIT4_MASK` = `0x1FFF` | 13 |
| Psys PL1, PL2 | `PSYS_POWER_LIMIT1_MASK`, `PSYS_POWER_LIMIT2_MASK` = `0x1FFFF`  | 17 |
| TPMI | `TPMI_POWER_LIMIT_MASK` = `0x3FFFF` | 18 |

## The cap range and the 0.55 x TDP floor

A percent CPU cap is turned into watts against a per-socket range: the catalog TDP at the top and `SocketCapMinFractionOfTDP x TDP` at the bottom, with `SocketCapMinFractionOfTDP = 0.55` (`SocketCapMinFractionOfTDP` and `SocketCapRangeW`, `pkg/hwinv/catalog.go`). The agent uses it on a node it caps over HTTP without RAPL files; the controller manager's twin takes the same range for its capped budget when the node reports none (`MinWattsPerSocket` and `MaxWattsPerSocket`, set in `enrichHardwareFromCatalog`, `cmd/controller-manager/twinstate.go`); the simulator takes only its top as the socket cap maximum in Kubernetes mode (no minimum is modelled, see `cpuCapFloorW`), and in standalone mode resolves an eco cap against the full range only on a CPU-only node with no hardware profile whose CPU the catalog knows (`CapForPctW`, `simulator/cmd/simulator/standalone.go`: a GPU node's CPU is not capped, a profile node with a writable PL1 gets the percentage of its RAPL maximum, and any other CPU-only node runs at a frequency scale); and the controller manager clamps an absolute cap to the same bounds with the same constant (`computeAbsoluteCPUCap`, `cmd/controller-manager/main.go`, `minW := maxW * hwinv.SocketCapMinFractionOfTDP`).

**The 0.55 has no published source.** It is assumed in `SocketCapMinFractionOfTDP` (`pkg/hwinv/catalog.go`). What the sources say:

- AMD publishes a default TDP and a cTDP range per part ([Hardware catalog](Hardware-Catalog#cpus)). The cTDP range is a configurable thermal design point, not a minimum power limit.
- AMD's HPC tuning guide for EPYC 9004, publication 58002 revision 1.7, section 4.1.3 "PPL (Package Power Limit)", page 21: "Every CPU has a maximum PPL limit. Ensure PPL=TDP. You can set PPL lower than the TDP minimum." [AMD-58002]. It gives no lower bound.
- Intel's ARK pages give a TDP and no minimum package power limit for the Xeon Gold 6530 and Platinum 8260 [INTEL-6530] [INTEL-8260].

So the low end of the cTDP range would be the wrong floor (it was, until the change "No cap below the hardware's" in `simulator/CHANGES.md`), and no vendor figure replaces it. 0.55 x TDP is a bound chosen so that percent caps stay in a range the model can reach; a real node reports its own range in its RAPL files (`constraint_N_max_power_uw`), and the agent prefers that range.

Worked example, 2x AMD EPYC 9654 (TDP 360 W): the range is 2 x 198 = 396 W to 720 W; a 60 % cap is 432 W and a 95 % cap 684 W. The SPECpower curve of this node peaks at 817 W [SPEC-01203], above the 720 W top of the range: a 100 % cap binds near full load.

For a CPU missing from the catalog, the twin sets the per-socket maximum to 5 W per core (`enrichHardwareFromCatalog`), an assumed figure.

A cap below `SIM_RAPL_CAP_MIN_W` (`cpuCapFloorW`, `nodephys.go`), 0 by default since no vendor publishes a minimum, is refused with an error; a cap the CPU cannot reach holds it at its lowest-frequency power.

## Intel and AMD frequency control

The model uses a continuous frequency scale. The drivers it stands for:

- `amd-pstate` uses ACPI CPPC, "finer grain frequency management" than legacy P-states, and exposes highest, nominal, lowest non-linear and lowest performance levels; in active mode the firmware picks the frequency from an EPP hint [LINUX-AMD-PSTATE].
- `intel_pstate` without HWP runs its powersave algorithm from a utilisation callback invoked "not more often than every 10 ms"; with HWP the processor selects P-states itself, steered by EPP [LINUX-INTEL-PSTATE].

Neither publishes a frequency table the simulator could quantise to, so the modelled node uses a continuous scale (an assumption); emulated nodes model the drivers and their governors ([Governors](Governors)).

## Telemetry and temperature

The exported CPU power is a first-order average of the instantaneous power with time constant `SIM_CPU_TELEMETRY_WINDOW_MS` (`stepNodeOnce`, `nodephys.go`); energy is the integral of the instantaneous power, not of the average (`stepNode`, `nodephys.go`).

Temperature heads for `ambient + P / wattsPerDeltaC` with time constant `SIM_CPU_THERMAL_TAU_MS` (`stepNodeOnce`, `nodephys.go`; `thermalTarget`, `nodephys.go`), and is reported in the telemetry whether or not throttling is on.

Throttling is off by default: both thresholds, `cpuThermalThrottleStartC` (`SIM_CPU_THERMAL_THROTTLE_START_C`) and `cpuThermalThrottleFullC` (`SIM_CPU_THERMAL_THROTTLE_FULL_C`), are 0. With both set, the throttle fraction rises linearly from 0 at the start temperature to 1 at the full temperature; it scales the throughput multiplier down by that fraction, and both CPU models lower power by up to 35 %. Both thresholds are meant to be set, the full one above the start:

- As environment variables, one is enough: the other takes 85 °C (start) or 97 °C (full).
- As node class keys, a threshold the class leaves unset comes from the base profile, which is 0 unless the environment sets the pair. A full threshold alone is accepted and throttles linearly from 0 °C: with `cpuThermalThrottleFullC: 97`, an idle 2x EPYC 9654 node on its curve (128 W, so 24 + 128 / 8 = 40 °C) already has a fraction of 40 / 97 = 0.41. A start threshold alone puts the start above the full threshold, which validation rejects: every class in `SIM_NODE_CLASS_CONFIG` is ignored, with only a warning in the log, and all nodes run on the base profile.

With the defaults, a 2x EPYC 9654 node at full load on its curve (817 W) heads for 24 + 817 / 8 = 126 °C. Under the former default thresholds of 85 and 97 °C it throttled fully, throughput fell to 0 and power to 141 W, and the node cooled, recovered and heated again: a limit cycle of the model, not of the hardware (`simulator/CHANGES.md`, row "Thermal throttling is opt-in"). The thermal constants are not calibrated against any platform.

## What changed and by how much

`simulator/CHANGES.md` lists every change since v0.2.3 that moved the energy of a modelled node, with its effect on a reference scenario and on the debug runs of experiments 01 to 03. The CPU rows: "A CPU cap lowers power, not delivered work", "A curve node throttles under its cap", "Catalog corrections" (the 9655 curve, A -1.3 % on the reference scenario), "The experiments read the embedded catalog" (A +108 % in experiment 01's debug run), "Artifact removals", "Catalog facts reach the model", "The analytic cap solver counts memory traffic", "Pool agents cap legacy CPU-only nodes in watts" and "No cap below the hardware's".
