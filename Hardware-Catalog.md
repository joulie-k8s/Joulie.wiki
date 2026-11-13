# Hardware catalog

The hardware catalog is `pkg/hwinv/assets/hardware.yaml`. It is embedded in the agent, the controller manager and the simulator (`defaultCatalogYAML`, `pkg/hwinv/catalog.go`), and a node is matched to an entry by its CPU and GPU model names after normalisation (aliases, `(R)` and `(TM)` dropped, a trailing `CPU @ 2.40GHz` dropped). This page gives, for every entry, the value the catalog holds, the official source that states it, and where the code reads it.

Code references name the symbol first (function, constant or YAML key), then its file (see [Home](Home) for which code).

`HARDWARE_CATALOG_PATH` (or `SIM_HARDWARE_CATALOG_PATH` for the simulator) names a file that replaces the embedded copy. The experiments read the embedded copy too, so a model their inventories name needs an entry, with an alias for each spelling the simulator sees (the raw name and its label-safe form); otherwise the node falls back to the generic model ([Hardware model limitations](Hardware-Model-Limitations#hardware-not-in-the-catalog)).

How the simulator uses these values is on [CPU power model](CPU-Power-Model) and [GPU power model](GPU-Power-Model). A value with no official source is marked assumed where it appears.

## Provenance labels

Each entry carries a `provenance` string. The labels in use:

| Label | Meaning in the catalog |
|---|---|
| `exact+official` | vendor figures plus a measured node curve (SPECpower) for this exact CPU |
| `official+proxy` | vendor figures; the curve field names another entry as `proxyFrom` |
| `official` | vendor figures only |
| `official+runtime+literature` | GPU: vendor maximum; the minimum comes from a runtime setting or a paper, as the comment on each entry says |

A `proxyFrom` entry gets no curve in the simulator. A proxy model type exists (`ProxyCurveCPUModel`, `simulator/pkg/phys/model.go`) but nothing outside its tests builds one; the simulator copies `proxyFrom.family` into a telemetry label only (`applyCatalogModelDefaults`, `simulator/cmd/simulator/modelresolve.go`; `cpuProxyFrom`, `simulator/cmd/simulator/main.go`). Such a CPU runs the analytic model with a peak of sockets x TDP, an assumption ([CPU power model](CPU-Power-Model#analytic-model)). `XEON_GEN5_GENERIC`, the proxy family of the Xeon Gold 6530, is not an entry of the catalog.

## CPUs

### Vendor figures

| Catalog key (`hardware.yaml`) | Cores / threads | Base / max boost (GHz) | Default TDP (W) | cTDP range (W) | Driver family | Source |
|---|---|---|---|---|---|---|
| `AMD_EPYC_9654` | 96 / 192 | 2.40 / 3.70 | 360 | 320 to 400 | `amd-pstate` | AMD EPYC 9004 data sheet LE-84301-00 [AMD-9004-DS]; cTDP: AMD product page [AMD-9654] |
| `AMD_EPYC_9534` | 64 / 128 | 2.45 / 3.70 | 280 | 240 to 300 | `amd-pstate` | [AMD-9004-DS]; cTDP: [AMD-9534] |
| `AMD_EPYC_9655` | 96 / 192 | 2.6 / 4.5 | 400 | 320 to 400 | `amd-pstate` | [AMD-9655] |
| `AMD_EPYC_9965` | 192 / 384 | 2.25 / 3.7 | 500 | 450 to 500 | `amd-pstate` | [AMD-9965] |
| `AMD_EPYC_9375F` | 32 / 64 | 3.8 / 4.8 | 320 | 320 to 400 | `amd-pstate` | [AMD-9375F] |
| `INTEL_XEON_GOLD_6530` | 32 / 64 | 2.1 / 4.0 | 270 | none published | `intel_pstate` | Intel ARK SKU 237249 [INTEL-6530] |
| `INTEL_XEON_PLATINUM_8260` | 24 / 48 | 2.40 / 3.90 | 165 | none published | `intel_pstate` | Intel ARK SKU 192474 [INTEL-8260] |

Notes:

- The AMD data sheet [AMD-9004-DS] lists base, boost, all-core boost and default TDP for the 9004 parts but no cTDP. The cTDP ranges, and all figures of the 9005 parts, come from the AMD product pages. They were read on 2026-10-27, and match what the emulated profiles recorded from the same pages (`sources.amd9534`, `simulator/pkg/hwemu/profiles/amd-epyc-9534-2s-energy-only.yaml`, fetched 2026-10-06). See [Sources](Sources).
- The catalog stores no core count: the core count comes from the node (`joulie.io/hw.cpu-cores` or the node's capacity). The cores above are for the reader.
- The Xeon Gold 6530 is ARK SKU 237249 [INTEL-6530].
- The cTDP range is a configurable TDP, not a power limit. Joulie does not use it as a cap floor; see [CPU power model](CPU-Power-Model#the-cap-range-and-the-055-x-tdp-floor).

### Measured node curves (SPECpower_ssj2008)

Three entries carry a `node2S` curve: the average active power of a two-socket server at each target load of a published SPECpower_ssj2008 result. Each result's overall ssj_ops/watt is given next to its figures, taken to be what SPEC's fair use rules require of any figure taken from a result (the rules themselves were not read for this wiki, see [Sources](Sources#spec-results)).

| Load | 2x EPYC 9654, result 01203 [SPEC-01203] | 2x EPYC 9655, result 01457 [SPEC-01457] | 2x EPYC 9965, result 01522 [SPEC-01522] |
|---|---|---|---|
| Active idle | 128 W | 126 W | 157 W |
| 10 % | 257 W | 273 W | 265 W |
| 20 % | 300 W | 329 W | 314 W |
| 30 % | 340 W | 383 W | 362 W |
| 40 % | 378 W | 433 W | 412 W |
| 50 % | 410 W | 482 W | 461 W |
| 60 % | 442 W | 531 W | 503 W |
| 70 % | 498 W | 579 W | 544 W |
| 80 % | 577 W | 625 W | 587 W |
| 90 % | 697 W | 675 W | 661 W |
| 100 % | 817 W | 751 W | 800 W |
| Overall ssj_ops/watt | 30,064 | 34,402 | 44,168 |
| System | ASUSTeK RS720A-E12-RS12 | Lenovo ThinkSystem SR645 V3 | ASUSTeK RS720A-E13-RS8U |
| Tested, published | Nov 23 2022, Dec 21 2022 | Sep 18 2024, Oct 10 2024 | Apr 7 2025, May 6 2025 |
| Catalog key | `AMD_EPYC_9654.measuredCurves.node2S`, `hardware.yaml` | `AMD_EPYC_9655.measuredCurves.node2S`, `hardware.yaml` | `AMD_EPYC_9965.measuredCurves.node2S`, `hardware.yaml` |

Every value in the table matches the full disclosure of its result (read 2026-10-27). The tuning of each run is part of the curve, and none is a default Kubernetes node:

- **01203 (9654)**: BIOS Power Profile "Efficiency Mode", Determinism set to Power, DfPstate 4, APBDIS 1, NPS4, memory at DDR3600; Linux `ondemand` governor with `up_threshold` 98 and `sampling_rate` 1000000; `pcie_aspm.policy=powersupersave`.
- **01457 (9655)**: BIOS `BoostFmax` set manually to 2750 MHz, so the CPUs never boost to their 4.5 GHz; memory at 4800 MHz; PCIe at Gen1; Windows Balanced plan.
- **01522 (9965)**: BIOS CPU maximum frequency 2300 MHz (the part boosts to 3.7 GHz), DfPstate 2, NPS4, DDR5200, PCIe at Gen1; Windows Power Saver plan with `PERFEPP 0`.

So each curve describes a server tuned for the SPECpower metric. A node boosting to its full clock draws more at full load than these curves say; how much is not published for these parts.

The emulated 2x EPYC 9654 profiles, `amd-epyc-2s-energy-only` and `amd-instinct-mi300x-8gpu` (`simulator/pkg/hwemu/profiles/`), run the 01203 curve too (`physics.cpu.model: catalog-curve`), split over their two packages. The catalog names `AMD_EPYC_9655` as the `proxyFrom` family of the EPYC 9375F, but no 9375F node runs the 9655 curve (see Provenance labels above).

A `node2S` curve on a node with another socket count is scaled, idle included, by sockets/2 (`applyCatalogModelDefaults`, `simulator/cmd/simulator/modelresolve.go`). No published curve of a one-socket node of these CPUs exists to check that scaling against; it is an assumption.

## GPUs

| Catalog key (`hardware.yaml`) | Maximum per board | Minimum cap per board | Source of the maximum | Source of the minimum |
|---|---|---|---|---|
| `NVIDIA_H100_NVL` | 400 W | 200 W | NVIDIA PB-11773-001_v01, Table 1 [NV-H100NVL-PB] | the same table |
| `NVIDIA_H100_SXM` | 700 W | 300 W | NVIDIA H100 product page, "Up to 700W (configurable)" [NV-H100] | lowest limit NVIDIA set itself: MLPerf Inference v4.0, `H100_SXM_80GBx8_MaxQ`, `power_limit = 300` [MLPERF-V40]; not a datasheet minimum |
| `NVIDIA_L40S` | 350 W | 200 W | NVIDIA PB-11470-001_v02, Table 1 [NV-L40S-PB] | none: the brief says "TBD W minimum"; 200 W is assumed |
| `AMD_INSTINCT_MI300X` | 750 W | 400 W | AMD Instinct MI300X data sheet [AMD-MI300X-DS] | Mayr et al., arXiv 2603.16164: "On AMD, power limits below 400 W were not reliably enforced and the GPUs drew more power than configured" (section 3.3) [MAYR-2026] |
| `AMD_RADEON_PRO_W7900` | 295 W | 200 W | AMD, Total Board Power 295 W [AMD-W7900] | none published; assumed |
| `INTEL_DATA_CENTER_GPU_FLEX_170` | 150 W (TBP) | not set | Intel ARK SKU 230019 [INTEL-FLEX170] | none published |
| `INTEL_DATA_CENTER_GPU_MAX_1100` | 300 W (TDP) | not set | Intel ARK SKU 232876 [INTEL-MAX1100] | none published |
| `INTEL_DATA_CENTER_GPU_MAX_1550` | 600 W (TDP) | not set | Intel ARK SKU 232873 [INTEL-MAX1550] | none published |

Board details from the same sources, for the reader:

| Board | Memory | Other published figures |
|---|---|---|
| H100 NVL | 94 GB | The H100 product page gives "350-400W (configurable)" [NV-H100]. Table 1: with the 16-pin cable strapped for 450 W or 600 W, 400 W maximum (default), 310 W power compliance limit, 200 W minimum; strapped for 300 W, 310 W maximum (default), 200 W minimum [NV-H100NVL-PB] |
| H100 PCIe (not in the catalog) | 80 GB | 350 W default and maximum, 200 W minimum (450 W or 600 W mode); 310 W and 200 W in 300 W mode; PB-11133-001_v02, November 2022 [NV-H100PCIE-PB] |
| L40S | 48 GB | 350 W default, 350 W maximum, "TBD W minimum"; passively cooled [NV-L40S-PB] |
| MI300X | 192 GB HBM3 | 750 W maximum TBP [AMD-MI300X-DS] |
| Radeon PRO W7900 | 48 GB GDDR6 | 295 W TBP [AMD-W7900] |
| Flex 170 | 16 GB GDDR6, 576 GB/s | 32 Xe-cores, 2050 MHz max dynamic clock [INTEL-FLEX170] |
| Max 1100 | 48 GB HBM2e | 56 Xe-cores, 1550 MHz [INTEL-MAX1100] |
| Max 1550 | 128 GB HBM2e | 128 Xe-cores, 1600 MHz [INTEL-MAX1550] |

Notes:

- The comment above `NVIDIA_H100_NVL.official.minBoardPowerW` (`hardware.yaml`) says no minimum is published for the NVL and borrows the 200 W of the H100 PCIe brief. The NVL brief itself, PB-11773-001_v01 (March 2024), publishes a 200 W minimum in Table 1, so the value is right and the comment's reason is not.
- A node with an Intel GPU and no `minBoardPowerW` gets a minimum cap of half the maximum in the simulator (`applyCatalogModelDefaults`, `simulator/cmd/simulator/modelresolve.go`): 75, 150 and 300 W. No source gives these; they are assumed. The agent on a real Intel node reads no minimum either: Level Zero Sysman reports the minimum limit as unknown (`sources.l0sysman`, `simulator/pkg/hwemu/profiles/intel-flex-170-4gpu.yaml`).
- `powerWindowMs` is the window the driver averages the reported board power over. Only the MI300X sets it, to 0: its driver reports the current socket power (`power1_input`, "instantaneous power", `amdgpu_pm.c`) and no average (`smu_v13_0_6_ppt.c`, Linux v6.17) [LINUX-AMDGPU-SRC], as AMD SMI documents for MI300 and later [AMDSMI-POWER]. No window is published for the other AMD and Intel boards.
- On a real node the driver reports its own range, which can differ from the catalog: the emulated profiles record an `nvidia-smi -q` capture of an H100 80GB HBM3 (driver 590.48.01) with a minimum power limit of 200 W (`sources.smih100`, `simulator/pkg/hwemu/profiles/nvidia-h100-sxm-4gpu.yaml`), and one of an L40S (driver 595.80) with 100 W (`sources.smil40s`, `simulator/pkg/hwemu/profiles/nvidia-l40s-4gpu.yaml`). These are third-party captures, not vendor documents, so the catalog keeps its values; the agent always prefers the range the node reports.

## Who reads the catalog

| Reader | What it takes | Where |
|---|---|---|
| Agent | per-socket CPU cap range for a node capped over HTTP without RAPL files | `SocketCapMinFractionOfTDP` and `SocketCapRangeW`, `pkg/hwinv/catalog.go`; `NodeCPUCapRangeW`, `pkg/hwinv/catalog.go` |
| Controller manager | CPU cap clamp per node: sockets x TDP down to 0.55 x that | `computeAbsoluteCPUCap`, `cmd/controller-manager/main.go` |
| Controller manager (twin) | per-socket CPU cap range for the capped budget (`SocketCapRangeW`) when the node reports none; 5 W per core when the CPU is not in the catalog either | `enrichHardwareFromCatalog`, `cmd/controller-manager/twinstate.go` |
| Controller manager | GPU cap range when the node reports none: the NodeTwin's GPU cap range starts at `minBoardPowerW`, and a percent cap turned into watts is raised to it | `minBoardPowerW`, `maxBoardPowerW` |
| Simulator | GPU maximum and minimum per board, GPU power window, CPU socket cap maximum, analytic peak sockets x TDP, `node2S` curve; in standalone mode, the full CPU cap range of a CPU-only node with no profile (`NodeCPUCapRangeW`, `simulator/cmd/simulator/standalone.go`) | `applyCatalogModelDefaults`, `simulator/cmd/simulator/modelresolve.go` |

The precedence in the simulator is: node class key, then environment variable, then catalog, then built-in constant ([CPU power model](CPU-Power-Model#where-the-numbers-come-from)).
