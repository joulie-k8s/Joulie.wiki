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

A cap bounds the power a CPU package or a GPU may draw; a governor chooses the frequency the hardware runs at below that bound, from the load it sees. Both act on one clock: the hardware runs at the lower of what the cap allows and what the governor chooses, and a binding RAPL cap wins over every CPU governor's choice. The native words mean different things on different drivers: `powersave` under `intel_pstate` in active mode is the driver's own P-state algorithm, not the generic governor that holds the minimum frequency, and an NVIDIA GPU has no performance level file, only clock locks. That is why Joulie speaks presets and maps them in one place.

A demand-driven GPU governor raises the clocks for the device's own kernels. Data another device writes into its memory runs no kernel on it, so the governor can leave the data-path clocks low while the copy runs; `sustained` holds them up and keeps idle gating, at some idle power. Whether those clocks bound a transfer depends on the family, which is why no default selects `sustained`.

The 80 % default is provisional: it comes from a simulated sweep whose saving rests on the assumed `clockBeta` and `memoryKneeFrac` of the [GPU clock model](GPU-Power-Model#the-clock-model-of-emulated-nodes) (`simulator/CHANGES.md`, row "The efficient GPU preset defaults to 80 %"), not from a measurement on hardware. Revisiting it with measured data is [#116](https://github.com/joulie-k8s/Joulie/issues/116).

## CPU: native settings

`chooseCPU` (`pkg/governor/cpu.go`) and `PlanCPU` (`pkg/governor/cpu.go`) map a CPU preset per cpufreq driver:

| Driver (mode) | `performance` | `balanced` | `efficiency` |
|---|---|---|---|
| `intel_pstate` (active) with HWP | `performance` | `powersave`, EPP `balance_performance` | `powersave`, EPP `balance_power` |
| `intel_pstate` (active) without HWP | `performance` | `powersave` | `powersave` |
| `amd-pstate-epp` (active) | `performance` | `powersave`, EPP `balance_performance` | `powersave`, EPP `balance_power` |
| `intel_cpufreq` (passive) with HWP | `performance` | `schedutil`, EPP `balance_performance` | `conservative`, EPP `balance_power` |
| `intel_cpufreq` without HWP and generic drivers (`acpi-cpufreq`, passive or guided `amd-pstate`, `cppc_cpufreq`, ...) | `performance` | `schedutil` | `conservative` |
| no cpufreq (as on many VMs) | not listed | not listed | not listed |

Rules of the mapping:

- A word is used only when `scaling_available_governors` (or `energy_performance_available_preferences`) lists it. `balanced` falls back to `ondemand` and `efficiency` to `schedutil`, and the result is then `equivalent` instead of `applied`; a preset with no usable word is left out of the node's `NodeHardware` `status.cpu.governor.presets`. On `intel_pstate` without HWP, `efficiency` is `powersave` with the result `equivalent`, since there is no EPP to bias.
- Under `performance`, amd-pstate-epp lists `performance` alone as an available preference, so there the agent takes the driver's full set (`default`, `performance`, `balance_performance`, `balance_power`, `power`, which it lists under `powersave`), and a preset's result does not change with the governor the node runs.
- Under `performance` no EPP is written: the kernel rejects a non-zero preference there.
- Boost is written only when the spec names it: the inverted `intel_pstate/no_turbo` on `intel_pstate` and `intel_cpufreq`, each policy's `boost` on `amd-pstate` and `amd-pstate-epp`, the global `cpufreq/boost` elsewhere, or each policy's `boost` where there is no global file. A node with none of them cannot take a `boost` word.
- On `acpi-cpufreq`, where the global `cpufreq/boost` and each `policyN/boost` both exist, every policy file reads 0 at boot while `cpufreq/boost` reads 1 and the CPUs boost: a policy file shows the core's per-policy flag, not the boost in effect. A policy write equal to what the file shows changes nothing, and a global write of a new state sets every policy. The agent writes the global file there.
- On drivers without an EPP file, `balanced` and `efficiency` differ only by `schedutil` against `conservative`.
- The same preset goes to every cpufreq policy of the node.

What the vendors and the kernel document about these words:

- The generic `performance` governor requests "the highest frequency, within the `scaling_max_freq` policy limit"; generic `powersave` requests "the lowest frequency, within the `scaling_min_freq` policy limit" [LINUX-CPUFREQ].
- Under `intel_pstate` in active mode, `performance` and `powersave` are the driver's own P-state selection algorithms, not the generic governors. With HWP, `performance` makes the driver "write 0 to the processor's Energy-Performance Preference (EPP) knob", and `powersave` leaves EPP at the last value set, which "usually causes the processor's internal P-state selection logic to be less performance-focused"; under `performance`, attempts to set EPP to a value other than 0 are rejected [LINUX-INTEL-PSTATE]. That is why the agent writes no EPP under `performance`.
- `amd-pstate` in active mode lets the CPPC firmware run the power algorithm from an EPP hint; in guided mode the driver requests a range and the "platform autonomously selects a performance level in this range" [LINUX-AMD-PSTATE]. The driver lists its EPP strings in `energy_performance_available_preferences`; Joulie's list is `AMDPstateEPPPreferences` (`pkg/governor/cpu.go`): `default`, `performance`, `balance_performance`, `balance_power`, `power`.
- `no_turbo` on `intel_pstate`: "If set (equal to 1), the driver is not allowed to set any turbo P-states" [LINUX-INTEL-PSTATE]. `amd-pstate` has a per-policy `boost` file "to enable or disable the boost feature on individual CPUs" [LINUX-AMD-PSTATE]. Joulie writes it through `CPUBoostWrites` (`pkg/governor/cpu.go`).

The mapping is tested against emulated nodes of each driver (`simulator/pkg/hwemu` profiles for `acpi-cpufreq`, `intel_cpufreq`, `intel_pstate` with HWP and `amd-pstate-epp`), not on hardware.

## CPU: how emulated nodes run a governor

An emulated node (emulate mode) runs the CPU and GPU governors its profile describes. The rules below apply to a profile with the governor facts, which every builtin profile has; a profile without them uses a simple rule (performance at the maximum, generic powersave at the minimum, any other governor linear in load). The standalone and Kubernetes-mode models keep the implied performance governor.

`GovernorStep` (`simulator/pkg/phys/governor.go`, which calls `governorStep`) returns the frequency a governor sets for one policy at every 100 ms substep. The rules are read from Linux v6.12:

| Governor | Rule in the model (function) | Kernel reference (v6.12) |
|---|---|---|
| `performance` | `scaling_max_freq` (`governorStep`, `governor.go`) | `cpufreq_performance.c:17` |
| `powersave` (generic) | `scaling_min_freq` (`governorStep`, `governor.go`) | `cpufreq_powersave.c:17` |
| `schedutil` | 1.25 x frequency ran at x busy share, to the lowest table entry at or above it (`schedutilKHz`, `governor.go`) | the documentation gives `f = 1.25 * f_0 * util / max` [LINUX-CPUFREQ]; `map_util_perf` returns `util + (util >> 2)` (`include/linux/sched/cpufreq.h:32-35`) [LINUX-SRC] |
| `ondemand` | maximum above `up_threshold`, else proportional to the load (`ondemandKHz`, `governor.go`) | `up_threshold` starts at `MICRO_FREQUENCY_UP_THRESHOLD` (95) on kernels that account idle time in microseconds, else `DEF_FREQUENCY_UP_THRESHOLD` (80) (`cpufreq_ondemand.c:21`) [LINUX-SRC] |
| `conservative` | step by `freq_step` per sampling period between `down_threshold` and `up_threshold` (`conservativeKHz`, `governor.go`) | `DEF_FREQUENCY_UP_THRESHOLD` 80, `DEF_FREQUENCY_DOWN_THRESHOLD` 20, `DEF_FREQUENCY_STEP` 5 (`cpufreq_conservative.c:31-33`) [LINUX-SRC]; the documentation gives `freq_step` "5 by default" and `down_threshold` "20 by default" [LINUX-CPUFREQ] |
| `userspace` | `scaling_setspeed` (`governorStep`, `governor.go`) | `cpufreq_userspace.c` |

On a three-entry acpi-cpufreq table a light load under `schedutil` sits at the lowest entry. A table driver with boost runs above its top entry, up to `cpuinfo_max_freq`, only when the governor sets that entry. The governor reads the busy share of the substep that ended, measured at the frequency the CPU ran at, so it reacts one substep late; a new load moves it at once, and the running frequency then ramps toward its choice with `freqRampMS`.

References marked [LINUX-SRC] or [LINUX-CPUFREQ] were read for this wiki; the others (`cpufreq_performance.c:17`, `cpufreq_powersave.c:17`, `cpufreq_userspace.c`) are as `governor.go` cites them.

Assumptions the file marks itself:

- Two ticks are taken as 2000 µs, assuming HZ 1000 (`dbsMinSamplingUS`, `governor.go`). HZ is set when the kernel is built; the Kconfig default, HZ 250, gives 8000 µs (`kernel/Kconfig.hz:6-8`) [LINUX-SRC]. Without a `sampling_rate` in the profile, `ondemand` and `conservative` sample every max(two ticks, the driver's transition delay), as the kernel does (`cpufreq_governor.c:22, 449-451`; `cpufreq.c:570-583`) [LINUX-SRC]. The delay follows the driver (`cpuGovTransitionDelayUS`, `simulator/pkg/hwemu/profile_governor.go`): 5000 µs on `intel_cpufreq` with HWP and 500 µs without (`intel_pstate.c:43-44`), 1000 µs on `amd-pstate` (`amd-pstate.c:53`), else 1.5 times `cpuinfo_transition_latency`, or 1000 µs when that is 0.
- `rate_limit_us` of schedutil is not applied; the governor reacting one step late stands in for it (`schedutilKHz` comment, `governor.go`). The documentation gives its default as 1.5 times the driver's transition latency, or 1 ms without one [LINUX-CPUFREQ].
- **`powersave` with HWP, and on `amd-pstate-epp`, is the hardware's own algorithm, which no vendor publishes.** The model uses an assumed shape (`hwpPowersaveKHz`, `governor.go`):

  ```text
  f = min + (max - min) x c(epp) x min(1, u x (1 + eppGain x (255 - epp) / 255))
  c(epp) = max(0.5, 1 - eppCeilingDrop x epp / 128)
  ```

  with `DefaultEPPGain` 1.0 and `DefaultEPPCeilingDrop` 0.2 (`governor.go`). The comment above them (`governor.go`) justifies 0.2 by "published full-load benchmarks" putting EPP 128 up to 1.25x slower than performance and 1.32x slower than EPP 32, without naming them. **No official source was found for these figures or for the shape.** At the shipped EPP 128 a fully loaded CPU runs at 0.8 of its range; EPP 0 reaches the maximum. Without an EPP file it is intel_pstate's own rule, 1.25 x the maximum x the busy share.

**Work in cycles.** A load's utilisation is measured at the frequency `performance` would run it at under the present limits; at a lower governor frequency the same work keeps the CPU busier, `u_eff = min(1, u x f_performance / f_governor)`, and package power uses `u_eff` in place of `u`: `P = idle + (max - idle) x (u_eff x act)^alpha x f^beta` on an analytic profile, and a `catalog-curve` profile, such as the 2x EPYC 9654 ones, reads its measured curve at `u_eff`, its dynamic part scaled by `f^beta`. The emulator's state reports `u_eff` as the package utilization and the governor sees it, so `schedutil` at a demand of 0.3 on a 2x EPYC 9654 runs at 1.5 GHz with the CPUs 74 % busy. Under `performance` `u_eff = u`. A binding RAPL or HSMP cap wins over every governor's choice.

**Throughput reference.** A CPU job's speed is `S(f_eff) / S(f_ref)` for its class, with `S` the knee model of [CPU power model](CPU-Power-Model#throughput-multiplier-and-the-knee), `f_eff` the frequency `scaling_cur_freq` shows (governor, boost and cap included) and `f_ref` what `performance` runs at with `scaling_max_freq` at `cpuinfo_max_freq` and the profile's boost, whatever the governor. Performance uncapped gives 1; generic `powersave` at full load on the 9654 gives `S(1.5 GHz) / S(3.7 GHz)`. A governor that runs slower draws less power for longer, so its energy per unit of work can go either way: whether a fixed job uses less energy under `performance` (race to idle) depends on the idle share of the power. On the shipped 2x Xeon 8260 profile (idle 40 of 165 W per package, `betaFreq` 1.43), EPP 255 uses about 3 % less energy than `performance` for a compute-bound job, and with a package idle of 140 W `performance` wins.

**Idle cost.** `physics.cpu.idleGovernorDeltaW` is added to an idle package (`u_eff` below 0.05) whose governor holds the top frequency; it is 0 in every builtin profile, so idle power is the same under every governor.

The CPU governor facts of the emulated profiles, all assumed, with the range experiments should sweep before trusting the sign of an effect:

| Fact | Builtin value | Sweep |
|---|---|---|
| `physics.cpu.idleGovernorDeltaW` | 0 W | 0 to 5 % of idle |
| `physics.cpu.eppGain` | 1.0 | 0.5 to 2 |
| `physics.cpu.eppCeilingDrop` | 0.2 | 0 to 0.25 |
| `physics.cpu.freqRampMS` | 500 ms | 5 to 500 ms |

The 2x Xeon 8260 profile's 165 W peak per package is the ARK TDP (`physics.cpu.maxPkgW`, `simulator/pkg/hwemu/profiles/intel-xeon-2s-rapl.yaml`) [INTEL-8260]; its 40 W idle is marked assumed in the profile (`physics.cpu.idlePkgW`).

## GPU: native settings

**NVIDIA** (`chooseNvidia`, `pkg/governor/nvidia.go`; `PlanNvidia`), every command `nvidia-smi -i <pci bus id>` as root:

| Preset | Ampere and Ada (A40, L40S) | Hopper and Blackwell (H100, H200) |
|---|---|---|
| `auto` | `-rgc`, `-rmc`, only to undo the agent's own lock | `-rgc`, same rule |
| `sustained` | `-lmc <max>,<max>` | no command: memory runs at its rated clock |
| `efficient` | `-lgc <min>,<ceiling>` | same |
| `low` | `-lgc <min>,<min>`, `-lmc <min>,<min>` | `-lgc <min>,<min>` |
| `peak` | `-lgc <max>,<max>`, `-lmc <max>,<max>` | `-lgc <max>,<max>` |

The clocks come from `nvidia-smi -q -d SUPPORTED_CLOCKS`. Results:

- `auto` issues `-rgc` and `-rmc` only to undo a lock in the agent's own record; with none, nothing is issued and the result is `equivalent`.
- `sustained` on Ampere and Ada is `equivalent` when the GPU lists one memory clock, as HBM parts do; on Hopper it is `equivalent`, since Hopper's memory runs at its rated clock and `-lmc` does not work there.
- The `efficient` ceiling is the highest supported graphics clock at or below the percentage of the maximum.
- A memory clock lock also bounds the graphics clock: at a lower memory clock a GPU offers only the lower graphics clocks (`SUPPORTED_CLOCKS` lists them per memory clock), so a lock at a low memory clock also holds the graphics clock at or below that memory clock's ceiling. The emulated GPUs model it (`gpus.clocks.supported.smMaxByMem`), in their power and speed and in `clocks.sm`.
- A lock cannot be read back, so the result is `applied-unverified` until busy samples of the clock query show the clocks within it. A lock the GPU cannot take, such as `-lmc` on a GPU without a run-time memory lock, makes `nvidia-smi` print `... is not supported for GPU <bus id>.` and `Treating as warning and moving on.` and exit 0; the agent reads that output as `unsupported`, never `applied`, records no lock, and resets the locks the same plan set before on that GPU, such as the `-lgc` of `low` on Ada when its `-lmc` is refused. An operator's own lock is never reset.
- A GPU older than Ampere has no mapping and gets no governor.

NVIDIA documents `-lgc` as "Supported on Volta+. Requires root", and for `-lmc`: "this option does not work on GPUs based on NVIDIA Hopper architectures; to lock memory clocks on those systems use --lock-memory-clocks-deferred instead" [NV-SMI]. The agent never uses application clocks: `-ac` "is deprecated and will be removed in in a future CUDA release" [NV-SMI]. Blackwell is mapped like Hopper without a source saying it behaves the same.

**AMD** (`chooseAMD`, `pkg/governor/amdgpu.go`; `PlanAMD`): `power_dpm_force_performance_level` in sysfs, as root, read back.

| Preset | Radeon PRO W7900 | MI210, MI250, MI250X | MI300X |
|---|---|---|---|
| `auto` | `auto` | `auto` | `auto` |
| `sustained` | `high` | `high` | not offered: the file takes only `auto`, `manual`, `perf_determinism` |
| `efficient` | not offered: its overdrive file needs a non-default `ppfeaturemask` bit, and its fine-grained sclk takes only two levels | `manual`, then `s 1 <MHz>` and `c` in `pp_od_clk_voltage`, one command per write, waiting for the table to print again before `c` | same as MI250 |
| `low` | `low` | `low` | not offered |
| `peak` | `profile_peak` | `profile_peak` | not offered |

The kernel documentation: under `auto` "the driver will attempt to dynamically select the optimal power profile"; under `low` and `high` "the clocks are forced to the lowest power state" and to "the highest power state"; the `profile_*` levels disable clock and power gating, and `profile_peak` sets all clocks to their highest levels; `pp_od_clk_voltage` on Vega20 and newer takes `s 0|1 <MHz>` and a `c` to commit [LINUX-AMDGPU]. The documentation does not list `perf_determinism`; the MI300X restriction comes from the driver source, `set_performance_level` of `smu_v13_0_6_ppt.c` (Linux v6.17, lines 1958-2011, quoted in `sources.smuv1306`, `simulator/pkg/hwemu/profiles/amd-instinct-mi300x-8gpu.yaml`).

The `efficient` ceiling is a whole number of MHz, never below the lowest sclk level. A write the driver refuses (`EINVAL`, `EOPNOTSUPP` or `EBUSY`) is reported `unsupported`, and one without the privilege (`EACCES`, `EPERM` or `EROFS`) `refused`.

The emulated MI300X takes caps down to 0 W (`gpus.limits.minW`, `simulator/pkg/hwemu/profiles/amd-instinct-mi300x-8gpu.yaml`), the minimum power limit its driver reports (`smu_v13_0_6_get_power_limit`, `smu_v13_0_6_ppt.c`, Linux v6.17) [LINUX-AMDGPU-SRC]; the catalog's 400 W minimum is the lowest cap a study saw enforced ([Hardware catalog](Hardware-Catalog#gpus)).

**Intel**: no GPU governor.

Every GPU of a node gets the same preset, and a node lists a preset in `NodeHardware` `status.gpu.governor.presets` only when every GPU accepts it. The GPU mappings are tested against emulated GPUs (`simulator/pkg/hwemu` profiles and the fake `nvidia-smi` and `rocm-smi`), not on hardware.

## Emulated nodes: preset names

The emulator names the preset a CPU package or a GPU runs (the `joulie.hw.governor.preset` attribute of its metrics) with the reverse mapping of `pkg/governor` (`ReverseCPU`, `ReverseAMD`, `ReverseNvidia`), on the facts the agent's discovery reads for that component, so the name is the preset whose plan the agent would write for that state:

- A preset that sets the state as its own wins over one that falls back to it: no NVIDIA lock reads `auto`, also where `sustained` changes nothing.
- A CPU state that no preset, or more than one, maps to has no name, such as a hand-written `ondemand` on a driver that has `schedutil`, which `balanced` picks first.
- An NVIDIA graphics lock from the lowest supported clock up to a supported clock, with no memory lock, reads `efficient` unless a fixed preset sets that same lock (the lowest clock alone is `low`).
- An amdgpu device at `manual` whose overdrive sclk range starts at the table's lowest clock and ends within the table reads `efficient`, whatever the ceiling: on MI300X, `manual` with any ceiling.
- A GPU of an architecture or family without a mapping table reports no preset.

The GPU clock physics of emulated nodes is on [GPU power model](GPU-Power-Model#the-clock-model-of-emulated-nodes).

## What Joulie writes, and what it leaves alone

- CPU: each policy's `scaling_governor`, then `energy_performance_preference` where the driver has one (never under `performance`, where the kernel rejects it), then boost when the spec names it. Never the driver mode (switching it resets every setting), `scaling_min_freq`, `scaling_max_freq` (the DVFS fallback owns it, and works under any governor), governor tunables, idle states, the uncore clock, EPB or HSMP.
- AMD GPU: sysfs as root, each write read back, because a tool's exit code proves nothing; `rocm-smi` and `amd-smi` are never used to set a governor.
- NVIDIA GPU: `nvidia-smi -i <pci bus id>` clock locks, and a reset only of a lock the agent set itself; never application clocks (`-ac`, `-rac`) or `--auto-boost-default`.
- GPUs are keyed by PCI bus id, never by a tool's index, because tools enumerate GPUs in different orders.
- Discovery is always on: the agent reads the CPU frequency landmarks (`cpuinfo_min_freq`, `cpuinfo_max_freq`, `base_frequency`) and the GPU clock ranges (the lowest and highest levels of the amdgpu `pp_dpm_*` tables; `nvidia-smi -q -d SUPPORTED_CLOCKS` and the `clocks.max.*` fields of the clock query) and publishes them in `NodeHardware` (`status.cpu.landmarks`, `status.gpu.governor.clockRangesMHz`). They are facts about the hardware, not telemetry: no component reads a running clock as an input to the twin or the policy.
- The agent records the state it found before its first write and restores it when a preset disappears, when writes are turned off, and on exit.

## Defaults and gates

Governor control is off by default behind the controller manager's `GOVERNOR_CONTROL` and the agent's `GOVERNOR_WRITES`; the policy's choice of preset per node has provisional defaults; a GPU node gets no CPU governor unless `CPU_GOVERNOR_ON_GPU_NODES` is true. No default selects `sustained`: an operator opts a GPU model in through the controller manager's `GPU_GOVERNOR_MODEL_PRESETS_JSON` once a measurement on that model shows the gain. Experiment 05 studies the presets in the simulator ([Governor exploration](Governor-Exploration)). Every energy effect of a preset in the simulator rests on the assumed parameters above until a clock sweep on each family measures them.
