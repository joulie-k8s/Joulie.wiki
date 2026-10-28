# Governors

A frequency governor chooses the clock a CPU or GPU runs at below its power cap. Joulie names one vendor-neutral preset per component in `NodeTwin.spec`; `pkg/governor` is the only place a preset becomes a native setting. This page gives the native settings each preset maps to, the kernel and vendor rules behind them, and how emulated nodes model each governor.

Characterising governors on real nodes ([#106](https://github.com/joulie-k8s/Joulie/issues/106)) would replace what emulated nodes assume about them with measurements.

Code references name the symbol first, then its file (see [Home](Home) for which code).

## Presets

| Component | Preset | Intent |
|---|---|---|
| CPU | `performance` | highest frequency within `scaling_max_freq` |
| CPU | `balanced` | demand-driven, quick ramp |
| CPU | `efficiency` | demand-driven with an energy bias |
| CPU | `boost` `on` or `off` | turbo, written only when the spec names it |
| GPU | `auto` | the vendor default |
| GPU | `sustained` | data-path clocks (memory, fabric) at their maximum, idle gating kept |
| GPU | `efficient` | compute clock under a ceiling, 80 % of its maximum by default (`DefaultCeilingPctOfMax`, `pkg/governor/types.go`) |
| GPU | `low` | every clock at its minimum; for experiments |
| GPU | `peak` | every clock at its maximum; for experiments |

The 80 % default is provisional: it comes from a simulated sweep whose saving rests on the assumed `clockBeta` and `memoryKneeFrac` of the [GPU clock model](GPU-Power-Model#the-clock-model-of-emulated-nodes) (`simulator/CHANGES.md`, row "The efficient GPU preset defaults to 80 %"), not from a measurement on hardware.

## CPU: native settings

`chooseCPU` (`pkg/governor/cpu.go`) and `PlanCPU` (`pkg/governor/cpu.go`) map a CPU preset per cpufreq driver:

| Driver (mode) | `performance` | `balanced` | `efficiency` |
|---|---|---|---|
| `intel_pstate` (active) with HWP | `performance` | `powersave`, EPP `balance_performance` | `powersave`, EPP `balance_power` |
| `intel_pstate` (active) without HWP | `performance` | `powersave` | `powersave` |
| `amd-pstate-epp` (active) | `performance` | `powersave`, EPP `balance_performance` | `powersave`, EPP `balance_power` |
| `intel_cpufreq` (passive) with HWP | `performance` | `schedutil`, EPP `balance_performance` | `conservative`, EPP `balance_power` |
| generic drivers (`acpi-cpufreq`, passive `amd-pstate`, `cppc_cpufreq`, ...) | `performance` | `schedutil` | `conservative` |

What the vendors and the kernel document about these words:

- The generic `performance` governor requests "the highest frequency, within the `scaling_max_freq` policy limit"; generic `powersave` requests "the lowest frequency, within the `scaling_min_freq` policy limit" [LINUX-CPUFREQ].
- Under `intel_pstate` in active mode, `performance` and `powersave` are the driver's own P-state selection algorithms, not the generic governors. With HWP, `performance` makes the driver "write 0 to the processor's Energy-Performance Preference (EPP) knob", and `powersave` leaves EPP at the last value set, which "usually causes the processor's internal P-state selection logic to be less performance-focused"; under `performance`, attempts to set EPP to a value other than 0 are rejected [LINUX-INTEL-PSTATE]. That is why the agent writes no EPP under `performance`.
- `amd-pstate` in active mode lets the CPPC firmware run the power algorithm from an EPP hint; in guided mode the driver requests a range and the "platform autonomously selects a performance level in this range" [LINUX-AMD-PSTATE]. The driver lists its EPP strings in `energy_performance_available_preferences`; Joulie's list is `AMDPstateEPPPreferences` (`pkg/governor/cpu.go`): `default`, `performance`, `balance_performance`, `balance_power`, `power`.
- `no_turbo` on `intel_pstate`: "If set (equal to 1), the driver is not allowed to set any turbo P-states" [LINUX-INTEL-PSTATE]. `amd-pstate` has a per-policy `boost` file "to enable or disable the boost feature on individual CPUs" [LINUX-AMD-PSTATE]. Joulie writes it through `CPUBoostWrites` (`pkg/governor/cpu.go`).

The mapping is tested against emulated nodes of each driver, not on hardware.

## CPU: how emulated nodes run a governor

`GovernorStep` (`simulator/pkg/phys/governor.go`, which calls `governorStep`) returns the frequency a governor sets for one policy at one 100 ms step. The rules are read from Linux v6.12:

| Governor | Rule in the model (function) | Kernel reference (v6.12) |
|---|---|---|
| `performance` | `scaling_max_freq` (`governorStep`, `governor.go`) | `cpufreq_performance.c:17` |
| `powersave` (generic) | `scaling_min_freq` (`governorStep`, `governor.go`) | `cpufreq_powersave.c:17` |
| `schedutil` | 1.25 x frequency ran at x busy share, to the lowest table entry at or above it (`schedutilKHz`, `governor.go`) | the documentation gives `f = 1.25 * f_0 * util / max` [LINUX-CPUFREQ]; `map_util_perf` returns `util + (util >> 2)` (`include/linux/sched/cpufreq.h:32-35`) [LINUX-SRC] |
| `ondemand` | maximum above `up_threshold`, else proportional to the load (`ondemandKHz`, `governor.go`) | `up_threshold` starts at `MICRO_FREQUENCY_UP_THRESHOLD` (95) on kernels that account idle time in microseconds, else `DEF_FREQUENCY_UP_THRESHOLD` (80) (`cpufreq_ondemand.c:21`) [LINUX-SRC] |
| `conservative` | step by `freq_step` per sampling period between `down_threshold` and `up_threshold` (`conservativeKHz`, `governor.go`) | `DEF_FREQUENCY_UP_THRESHOLD` 80, `DEF_FREQUENCY_DOWN_THRESHOLD` 20, `DEF_FREQUENCY_STEP` 5 (`cpufreq_conservative.c:31-33`) [LINUX-SRC]; the documentation gives `freq_step` "5 by default" and `down_threshold` "20 by default" [LINUX-CPUFREQ] |
| `userspace` | `scaling_setspeed` (`governorStep`, `governor.go`) | `cpufreq_userspace.c` |

References marked [LINUX-SRC] or [LINUX-CPUFREQ] were read for this wiki; the others (`cpufreq_performance.c:17`, `cpufreq_powersave.c:17`, `cpufreq_userspace.c`) are as `governor.go` cites them.

Assumptions the file marks itself:

- The sampling interval of `ondemand` and `conservative` is taken as 2000 µs, assuming HZ 1000 and a transition delay under 2 ms (`defaultDBSSamplingUS`, `governor.go`). The documentation says the default "is to add a 50% breathing room to `cpuinfo_transition_latency`" [LINUX-CPUFREQ], which depends on the platform.
- `rate_limit_us` of schedutil is not applied; the governor reacting one step late stands in for it (`schedutilKHz` comment, `governor.go`). The documentation gives its default as 1.5 times the driver's transition latency, or 1 ms without one [LINUX-CPUFREQ].
- **`powersave` with HWP, and on `amd-pstate-epp`, is the hardware's own algorithm, which no vendor publishes.** The model uses an assumed shape (`hwpPowersaveKHz`, `governor.go`):

  ```text
  f = min + (max - min) x c(epp) x min(1, u x (1 + eppGain x (255 - epp) / 255))
  c(epp) = max(0.5, 1 - eppCeilingDrop x epp / 128)
  ```

  with `DefaultEPPGain` 1.0 and `DefaultEPPCeilingDrop` 0.2 (`governor.go`). The comment above them (`governor.go`) justifies 0.2 by "published full-load benchmarks" putting EPP 128 up to 1.25x slower than performance and 1.32x slower than EPP 32, without naming them. **No official source was found for these figures or for the shape.**

**Work in cycles.** A load's utilisation is measured at the frequency `performance` would run it at; at a lower governor frequency the same work keeps the CPU busier, `u_eff = min(1, u x f_performance / f_governor)`, and package power uses `u_eff`. Job speed is `S(f_eff) / S(f_ref)` with `f_ref` the frequency of `performance` at `cpuinfo_max_freq` with the profile's boost. Whether a slower governor saves energy then depends on the idle share of the package power: on the shipped 2x Xeon 8260 profile (idle 40 of 165 W per package, `betaFreq` 1.43), EPP 255 uses about 3 % less energy than `performance` for a compute-bound job (website, hardware page section 6.8). That profile's 165 W peak per package is the ARK TDP (`physics.cpu.maxPkgW`, `simulator/pkg/hwemu/profiles/intel-xeon-2s-rapl.yaml`) [INTEL-8260]; its 40 W idle is marked assumed in the profile (`physics.cpu.idlePkgW`).

## GPU: native settings

**NVIDIA** (`chooseNvidia`, `pkg/governor/nvidia.go`; `PlanNvidia`), every command `nvidia-smi -i <pci bus id>` as root:

| Preset | Ampere and Ada (A40, L40S) | Hopper and Blackwell (H100, H200) |
|---|---|---|
| `auto` | `-rgc`, `-rmc`, only to undo the agent's own lock | `-rgc`, same rule |
| `sustained` | `-lmc <max>,<max>` | no command: memory runs at its rated clock |
| `efficient` | `-lgc <min>,<ceiling>` | same |
| `low` | `-lgc <min>,<min>`, `-lmc <min>,<min>` | `-lgc <min>,<min>` |
| `peak` | `-lgc <max>,<max>`, `-lmc <max>,<max>` | `-lgc <max>,<max>` |

NVIDIA documents `-lgc` as "Supported on Volta+. Requires root", and for `-lmc`: "this option does not work on GPUs based on NVIDIA Hopper architectures; to lock memory clocks on those systems use --lock-memory-clocks-deferred instead" [NV-SMI]. The agent never uses application clocks: `-ac` "is deprecated and will be removed in in a future CUDA release" [NV-SMI]. Blackwell is mapped like Hopper without a source saying it behaves the same.

**AMD** (`chooseAMD`, `pkg/governor/amdgpu.go`; `PlanAMD`): `power_dpm_force_performance_level` in sysfs, as root, read back.

| Preset | Radeon PRO W7900 | MI210, MI250, MI250X | MI300X |
|---|---|---|---|
| `auto` | `auto` | `auto` | `auto` |
| `sustained` | `high` | `high` | not offered: the file takes only `auto`, `manual`, `perf_determinism` |
| `efficient` | not offered | `manual`, then `s 1 <MHz>` and `c` in `pp_od_clk_voltage` | same as MI250 |
| `low` | `low` | `low` | not offered |
| `peak` | `profile_peak` | `profile_peak` | not offered |

The kernel documentation: under `auto` "the driver will attempt to dynamically select the optimal power profile"; under `low` and `high` "the clocks are forced to the lowest power state" and to "the highest power state"; the `profile_*` levels disable clock and power gating, and `profile_peak` sets all clocks to their highest levels; `pp_od_clk_voltage` on Vega20 and newer takes `s 0|1 <MHz>` and a `c` to commit [LINUX-AMDGPU]. The documentation does not list `perf_determinism`; the MI300X restriction comes from the driver source, `set_performance_level` of `smu_v13_0_6_ppt.c` (Linux v6.17, lines 1958-2011, quoted in `sources.smuv1306`, `simulator/pkg/hwemu/profiles/amd-instinct-mi300x-8gpu.yaml`).

**Intel**: no GPU governor.

## Defaults and gates

Governor control is off by default behind the controller manager's `GOVERNOR_CONTROL` and the agent's `GOVERNOR_WRITES`; a GPU node gets no CPU governor unless `CPU_GOVERNOR_ON_GPU_NODES` is true. No default selects `sustained`: an operator opts a GPU model in once a measurement on that model shows the gain. Every energy effect of a preset in the simulator rests on the assumed parameters above until a clock sweep on each family measures them.
