# Hardware model limitations

What the hardware models of Joulie aim for, what happens on hardware they do not describe, and the caveats and limitations to keep in mind when reading simulator output or designing a calibration. The user page, [Hardware modeling](https://joulie-k8s.github.io/Joulie/main/docs/hardware/hardware-modeling/), gives the overview; the models themselves are on [CPU power model](CPU-Power-Model), [GPU power model](GPU-Power-Model) and [Governors](Governors), and the catalog on [Hardware catalog](Hardware-Catalog). Each page marks the values it gives as sourced, assumed, a design choice or a fit.

Code references name the symbol first, then its file (see [Home](Home) for which code).

## Hardware not in the catalog

Joulie does not require every platform to be in the catalog. Hardware is resolved in this order:

1. discover or provide raw CPU and GPU hardware facts (the agent's discovery, or the simulator's node labels);
2. match those facts against the catalog when possible (`MatchNode`, `pkg/hwinv/catalog.go`): names are normalised (lower case, `(R)` and `(TM)` dropped in both their raw and label-safe spellings, a trailing clock such as `CPU @ 2.40GHz` dropped) and matched against the catalog keys and aliases;
3. start from a generic base model when the catalog has no entry (`defaultBaseModelFromEnv`, `simulator/cmd/simulator/modelresolve.go`);
4. apply any explicit simulator overrides from `SIM_NODE_CLASS_CONFIG`;
5. enrich with measured or proxy catalog data where available (`applyCatalogModelDefaults`, `simulator/cmd/simulator/modelresolve.go`).

The CPU and the GPU fall back independently: an unresolved subsystem runs the generic model, or no throttling, depending on what capability exists. For a platform outside the catalog the system still works, with less realism and less hardware-specific information:

- no measured CPU curve from the catalog;
- no official or proxy provenance for that platform;
- no GPU board power from the catalog, so the simulator caps such a GPU between 80 and 300 W unless a class or a variable says otherwise ([CPU power model](CPU-Power-Model#where-the-numbers-come-from) gives the precedence);
- so more reliance on the generic model and on the overrides an operator provides.

An unknown platform is treated as a generic or manually overridden platform, not as a calibrated catalog entry. For the real agent, the control backends still use the limits the node reports at runtime, but there may be less model-specific information for resolving a normalised cap, or for deterministic experiments in the simulator. Unknown hardware is meant to degrade realism, not to break the control loop.

## What the models aim for

The models sit between a toy "utilization in, watts out" simulator and a cycle-accurate architectural simulator. They do not reproduce transistor-level behaviour; they aim at the operational behaviours that matter for cluster control:

- realistic cap ranges;
- a non-linear load to power response;
- different slowdown curves for different workload regimes;
- a non-zero settling time for controls;
- thermal effects in sustained runs;
- averaged telemetry that resembles what operators observe.

They blend official vendor and runtime constraints, public benchmark priors such as SPECpower, and explicit proxy assumptions where no curve is published. The standard aimed for: realistic enough to study control-loop behaviour, policy trade-offs and heterogeneous-cluster dynamics; transparent enough that each assumption traces back to code, documentation or a published source; honest enough to say when a result depends on a proxy rather than a calibration. Any proxy is meant to be replaceable by a measured curve from bare-metal runs.

The workload model is not a cycle-accurate roofline simulator. It takes explicit per-job signals (`cpuUtilization`, `gpuUtilization`, `memoryIntensity`, `ioIntensity`, `cpuFeedIntensityGpu`) rather than a coarse workload label, in the spirit of roofline reasoning about bottlenecks, and is a better approximation than one slowdown curve for every workload. The effects of the signals:

- high CPU utilization with low memory and IO intensity behaves like a compute-bound CPU workload;
- high memory intensity softens the CPU's sensitivity to DVFS and RAPL and reduces the power growth driven by switching activity;
- high IO intensity softens CPU slowdown further;
- compute-bound GPU jobs lose throughput earlier under power caps;
- memory- or bandwidth-bound GPU jobs can stay close to peak throughput until the cap drops below their natural power draw;
- GPU jobs with a high CPU feed intensity also slow down when the CPU side is throttled.

The coefficients behind these effects are on [CPU power model](CPU-Power-Model#throughput-multiplier-and-the-knee) and [GPU power model](GPU-Power-Model#the-capped-board-model).

## Known caveats

- **GPU power telemetry is not always instantaneous.** On many NVIDIA GPUs, NVML power usage is averaged over a one-second window [NVML]; the MI300X reports its current socket power [LINUX-AMDGPU-SRC] [AMDSMI-POWER]. The simulator exports an averaged power view next to its instantaneous model ([GPU power model](GPU-Power-Model#telemetry)), so a telemetry trace can look smoother and slower than the power changes beneath it. The same holds for the CPU's averaged signal ([CPU power model](CPU-Power-Model#telemetry-and-temperature)): the simulator should not be easier to read than the real cluster.
- **GPU sampling tools can miss short behaviour.** FinGraV reports that on the MI300X an AMD-internal power logger averages each sample over the last 1 ms, that native samplers often read only every tens of milliseconds, and that public tools such as `amd-smi` may average over longer windows; a kernel shorter than the window then does not show in the reported power, so a power profile depends on the window (Singhania et al., sections III and IV-A) [FINGRAV-2024]. The Joulie docs also cited "Part-time Power Measurements on GPUs" (arXiv 2502.16242) for `nvidia-smi`-style sampling missing parts of a run; it was not read for this wiki ([Sources](Sources#sources-the-website-cites-that-this-wiki-did-not-check)).
- **CPU package power limits are windowed averages, not hard instantaneous clamps.** The result depends on time windows, scheduler callbacks and platform-specific control loops [LINUX-POWERCAP]. The model's single time constant stands for them ([CPU power model](CPU-Power-Model#cap-enforcement)).
- **Cap dynamics depend on workload and platform generation.** The Joulie docs cited Ostapenco et al. (ICA3PP 2024) for RAPL settling times from sub-second to several seconds, which differ across systems and between CPU-bound and memory-bound workloads. It was not read for this wiki.
- **GPU capping at system scale.** The Joulie docs cited Zhao et al., "Sustainable Supercomputing for AI: GPU Power Capping at HPC Scale" (arXiv 2402.18593), for lower temperatures and power coexisting with a modest performance cost, depending on the workload mix and operating point. It was not read for this wiki.
- **Thermal throttling depends on the workload and the environment.** The thermal model is first order: useful for cluster-control realism, not a model of the chassis airflow.
- **Emulated overdrive accepts a combined write.** The emulated `pp_od_clk_voltage` takes `s 1 <MHz>` and `c` in one write, one command per line; the kernel takes one command per write and fails that combined write with `EINVAL`. The agent writes each command on its own and waits for the file to print its table again before `c`, so it works on both.
- **Unknown hardware falls back gracefully, with less realism** (see above): predictions are less trustworthy when the platform has no measured or proxy catalog data.

The models are useful for control-loop experiments, grounded in public measurements and vendor semantics where they exist, and meant to be calibrated further on real hardware when those nodes are available.

## Limitations

- GPU behaviour is validated in the simulator first; bare-metal GPU calibration is pending.
- CPU models without a published measured curve run on the analytic model, and the GPU model parameters are assumptions or fits ([GPU power model](GPU-Power-Model#defaults)).
- Vendor APIs expose minimum and maximum cap ranges, but the internal power management behaviour can still depend on firmware and board design.
- The thermal model is a first-order approximation; it does not model fan curves, hotspot sensors, package-to-package coupling or chassis airflow.
- The workload-boundness model is a weighted blend of classes; it is not calibrated from per-application traces for any workload family.
- The governor and clock physics of emulated nodes uses assumed parameters ([Governors](Governors), [GPU power model](GPU-Power-Model#the-clock-model-of-emulated-nodes)); no governor or clock sweep has been measured on hardware yet, so the governor presets' energy effects are directions to test, not results.
- An emulated secondary die (`gpus.secondaryDies`) has the files and the refused writes of the real one, but no limit of its own: the package limit its primary holds bounds the primary alone, since how the firmware shares it between the dies is not published. No builtin profile has secondary dies for that reason.
