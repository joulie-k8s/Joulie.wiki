# GPU sharing and backends

How Joulie counts the GPUs of a node when they are shared or partitioned, how it caps them, and the commands and files each vendor backend of the agent uses. The user page, [GPU support](https://joulie-k8s.github.io/Joulie/main/docs/hardware/gpus/), keeps the support tables; this page holds the mechanism behind them. Governors of GPUs are on [Governors](Governors), the simulator's GPU physics on [GPU power model](GPU-Power-Model).

Code references name the symbol first, then its file (see [Home](Home) for which code). `main.go`, `amdgpu.go` and `intelgpu.go` are under `cmd/agent/` throughout.

## Which nodes are GPU nodes

A node is a GPU node when its agent lists GPUs in `NodeHardware`, when its labels state a GPU count, or when it advertises a GPU resource. Every component reads the resources the same way (`GPUResourceKind` and `GPUResourceShare`, `pkg/api/gpuresources.go`): a whole GPU counts 1, a MIG device of the mixed strategy its compute slices out of 7 (`migSlicesPerGPU`), an AMD partition of the mixed naming strategy 1 over the partitions of its compute mode (`amdComputePartitions`: SPX 1, DPX 2, TPX 3, QPX 4, CPX 8), and a renamed time-slicing or MPS replica the device it shares, because a replica can drive it alone while the other replicas idle. The Intel monitoring and share resources (`gpu.intel.com/i915_monitoring`, `gpu.intel.com/millicores` and the like) are not GPUs. The counts are an estimate: a MIG device of a GPU with four slices, such as the A30, counts less than it is.

A DRA node advertises no GPU resource: it is a GPU node when GPU feature discovery labels its count or its agent lists GPUs.

An Intel GPU node (`gpu.intel.com/i915`, `gpu.intel.com/xe`) is a GPU node too. Intel's NFD rules name a data center GPU in `gpu.intel.com/product` (`Flex_170`, `Max_1550`), which `GPU_PRODUCT_LABEL_KEYS` reads.

GPU feature discovery appends `-MIG-<profile>`, `-MIG-INVALID` or `-SHARED` to `nvidia.com/gpu.product`. Joulie reads the product without them (`GPUProductBase`, `pkg/api/gpuresources.go`), for the catalog, the GPU family and the `GPU_MODEL_CAPS_JSON` and `GPU_GOVERNOR_MODEL_PRESETS_JSON` keys.

## The GPU count a cap multiplies

The cap is per physical GPU. The count it multiplies comes, in this order:

1. from the agent's `NodeHardware`. The NVIDIA inventory lists physical GPUs, not MIG devices; the AMD inventory lists one device per compute partition, so on a partitioned AMD node the count is its partitions; the Intel inventory lists one device per discrete GPU PCI function, so a two-tile Max 1550 is one GPU;
2. from `joulie.io/hw.gpu-count`;
3. from GPU feature discovery's `nvidia.com/gpu.count`, which counts physical GPUs except when the single MIG strategy exposes MIG devices (product suffixed `-MIG-`);
4. from Intel's NFD rule label `gpu.intel.com/device.count`, which counts the Flex and Max GPUs whatever `shared-dev-num` the Intel device plugin runs with;
5. last, from the units of the node's GPU resources, which count MIG devices, partitions and replicas.

Steps 2 to 4 are `GPUCountFromLabels` (`pkg/api/gpuresources.go`). On a node with two GPU models GPU feature discovery labels the count of one of them, so the agent's count comes first.

## Caps on shared and partitioned GPUs

NVML sets a power limit per device and has none per MIG instance, so the cap of a shared or partitioned GPU holds every MIG instance and replica on it, as a RAPL cap holds every pod on a CPU. A shared or partitioned GPU node is planned like any GPU node: the GPU cap of its profile, no eco CPU cap, and the GPU governor when governor control is on. The scheduler extender keeps performance pods off eco nodes, so every tenant of an eco GPU accepted eco; a node whose MIG instances must run at full clocks is kept out of Joulie with `joulie.io/reserved=true`. A MIG reconfiguration resets the GPU and its limit, and the agent sets the cap again at its next reconcile. The limit of a MIG-enabled GPU follows the NVML documentation; it has not been measured on hardware.

Joulie's GPU capping is node-level, not a GPU slicing API: GPU resource requests are independent of Joulie's workload classes.

## Emulated exposures

The emulated nodes of `simulator/pkg/hwemu` render every NVIDIA exposure (`gpus.exposure`: `whole`, `mig-single`, `mig-mixed`, `timeslice-rename`, `timeslice-norename`, `dra`) and an Intel Flex 170 node under i915 or xe (`intel-flex-170-4gpu`, whole GPUs as `gpu.intel.com/i915` or `gpu.intel.com/xe`). AMD partitions are covered by unit and contract tests only. The secondary dies of a two-die AMD package render as the kernel shows them, `power1_cap` and `power1_cap_default` 0 and writes refused with `EINVAL` (`gpus.secondaryDies`); a test profile of four MI250X in `cmd/agent/testdata/hwemu-profiles` runs the agent over them.

## Agent host backends

The agent calls the vendor command-line tools and reads sysfs; it links no vendor library. Measured GPU power reaches the twin through Prometheus (`hw.power`, `hw.energy`), never through these calls. When a capability is unavailable or unsupported, the status is `blocked` rather than failing the whole reconcile loop.

### NVIDIA (`nvidia-smi`)

- Caps (`listNvidiaDevices`, `applyNvidiaGPUCap`, `main.go`): `nvidia-smi --query-gpu=index,power.min_limit,power.max_limit,power.limit,power.draw,name,power.default_limit` for the cap range, the current limit and the default limit, and `nvidia-smi -i <index> -pl <W>` to set a per-device limit, run only for a GPU whose current limit differs from the cap. `NodeHardware` publishes the driver's `power.default_limit` as `gpu.capRangePerGpu.defaultWatts` (`nvidiaDefaultLimit`, `main.go`), and the maximum when `nvidia-smi` prints none.
- A GPU whose limits print a token such as `[N/A]` has no settable power limit (`nvidiaCapSets`, `main.go`): it is never written, and its GPU cap ends `blocked`, while the other GPUs of a mixed node are capped.
- Governors: `nvidia-smi --query-gpu=pci.bus_id,clocks.sm,clocks.mem,clocks.max.sm,clocks.max.mem,pstate,clocks_throttle_reasons.active` (again with `clocks_event_reasons.active` when a driver rejects that field) and `nvidia-smi -q -d SUPPORTED_CLOCKS` for discovery, and `nvidia-smi -i <pci bus id>` with `-lgc`, `-lmc`, `-rgc` or `-rmc` to set or reset clock locks. A lock has no getter, so the clock query is also how the agent sees a lock in use.

### AMD (amdgpu sysfs)

- Caps (`listAmdDevices`, `applyAmdGPUCap`, `amdgpu.go`): the amdgpu hwmon device of each GPU, `/sys/bus/pci/devices/<pci bus id>/hwmon/hwmon<N>/` (`amdgpuHwmonDir`), as root, each write read back: `power1_cap_min` and `power1_cap_max` for the cap range, and `power1_cap` for the current cap, written in whole watts as microwatts only for a GPU whose cap differs. The agent runs no AMD tool to read or set a cap; `rocm-smi --showproductname` is only a vendor probe.
- The range is the driver's, so a 100 % cap is `power1_cap_max`; on a Radeon with overdrive on, that is above the board's default limit. `defaultWatts` is the maximum: the driver sets `power1_cap_default` from the cap in force whenever it initialises the GPU, so the agent does not read it.
- A device whose `power1_cap` reads 0, the secondary die of a package whose primary holds the cap, is counted and never written (`amdgpuOwnCap`, `amdgpuCapSets`). A device without `power1_cap`, such as an APU's integrated GPU, is not counted as a GPU.
- Power domains: an MI250X is two GCDs, two amdgpu devices and two `amd.com/gpu`, and the cap the agent writes to the primary limits both, so its range, 0 to 560 W, is the package's, and a per-GPU cap there limits two `amd.com/gpu`. `NodeHardware` publishes `gpu.powerDomains`, the GPUs that hold a limit, 4 on four MI250X against a count of 8; the twin's GPU TDP and capped budget, the planned node power and the extender's GPU estimate multiply the per-GPU maximum by it instead of the count (`GPUPowerDomains`, `pkg/api/gpuresources.go`).
- A GPU that is runtime suspended keeps the cap the agent last set.
- Identification: the NFD labels, `rocm-smi --showproductname` or the amdgpu hwmon devices themselves identify an AMD node.
- Governors: amdgpu sysfs under `/sys/bus/pci/devices/<pci bus id>/`, as root, each write read back: `power_dpm_force_performance_level`, the `pp_dpm_sclk`, `pp_dpm_mclk` and `pp_dpm_fclk` tables for the clock ranges, and `pp_od_clk_voltage` for a compute clock ceiling. `rocm-smi` and `amd-smi` are never used to set a governor.

### Intel (`host-intel`, i915 and xe sysfs)

- Caps (`listIntelDevices`, `applyIntelGPUCap`, `intelgpu.go`): the hwmon device the i915 or xe driver registers under each discrete GPU, `/sys/bus/pci/devices/<pci bus id>/hwmon/hwmon<N>/` (`intelGPUHwmon`), as root, each write read back. The cap is the sustained limit PL1: `power1_max` under i915, and under xe the first of `power1_max` (card) and `power2_max` (package), which on Flex and Max is `power2_max` from Linux 6.10 (`intelGPUCapFile`). It is written in whole watts as microwatts only for a GPU whose limit differs. No Intel tool (`xpu-smi`, Level Zero) is used.
- The range is at most `power<N>_rated_max`, the default limit (`intelRatedFile`), with no known minimum: the hardware clamps a limit to bounds sysfs does not show, and a clamped limit reads back different, which is an `error` naming the bus id. So a 100 % cap is `power<N>_rated_max`, and a cap above it is `blocked`. A GPU without `power<N>_rated_max` is never written (`intelGPURanged`, `intelGPUUnknownRange`).
- Integrated GPUs have no such hwmon and are not counted.
- Identification: Intel's data center family labels (`gpu.intel.com/family` `Flex_Series` or `Max_Series`), an Intel display PCI label that such a hwmon confirms, or the hwmon devices themselves (`intelGPULabelled`, `intelGPUSysfsPresent`).
- Governors: none.

## Known limitations

- Intel GPUs without a default limit in sysfs are not capped. The xe platforms whose limits go through the firmware mailbox (Battlemage, Crescent Island), and Flex under Intel's out-of-tree i915 (`intel-gpu-i915-backports`, which gives DG2 no `power1_rated_max`), show no `power<N>_rated_max`, so the range is unknown and the GPU cap ends `blocked` with `the power limit range of the Intel GPUs is unknown`.
- A GPU node whose GPUs cannot be capped (Intel GPUs with no default limit in sysfs, NVIDIA GPUs that print `[N/A]` for their power limits) gets neither a GPU cap nor the eco CPU cap, unless `CPU_ECO_CAP_ON_UNCAPPABLE_GPU_NODES` is true: then a GPU node whose `NodeHardware` reports no GPU control gets the CPU eco cap of its profile.
- GPU support has been validated in the simulator only; the host code paths are written for bare metal, and no bare-metal GPU node has run them yet.
