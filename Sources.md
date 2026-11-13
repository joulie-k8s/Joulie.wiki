# Sources

Every source cited on this wiki, by the key the pages use. [Home](Home) says which code the references on the other pages describe. "Read" gives the date the source was read for this wiki and what was read; a source that could not be read directly says so. Preprints are marked: they are not peer reviewed.

## Vendor specifications: CPUs

| Key | Source | Read |
|---|---|---|
| AMD-9004-DS | AMD, "AMD EPYC 9004 Series Processors" data sheet, LE-84301-00, 11/22. Copy hosted by Microway: <https://microway.com/wp-content/uploads/2024/04/AMD-EPYC-9004-Series-Processors-Data-Sheet.pdf> | 2026-10-27, page 2 table: cores, threads, base, boost, all-core boost, default TDP |
| AMD-9654 | AMD EPYC 9654 product page, <https://www.amd.com/en/products/processors/server/epyc/4th-generation-9004-and-8004-series/amd-epyc-9654.html> | 2026-10-27, read with curl over HTTP/1.1 (WebFetch timed out): 96 cores, default TDP 360 W, cTDP 320 to 400 W |
| AMD-9534 | AMD EPYC 9534 product page, <https://www.amd.com/en/products/processors/server/epyc/4th-generation-9004-and-8004-series/amd-epyc-9534.html> | 2026-10-27, as for AMD-9654: 64 cores, 2.45 GHz base, default TDP 280 W, cTDP 240 to 300 W |
| AMD-9655 | AMD EPYC 9655 product page, <https://www.amd.com/en/products/processors/server/epyc/9005-series/amd-epyc-9655.html> | 2026-10-27, as for AMD-9654: 96 cores, 2.6 / 4.5 GHz, default TDP 400 W, cTDP 320 to 400 W |
| AMD-9965 | AMD EPYC 9965 product page, <https://www.amd.com/en/products/processors/server/epyc/9005-series/amd-epyc-9965.html> | 2026-10-27, as for AMD-9654: 192 cores, 2.25 / 3.7 GHz, default TDP 500 W, cTDP 450 to 500 W |
| AMD-9375F | AMD EPYC 9375F product page, <https://www.amd.com/en/products/processors/server/epyc/9005-series/amd-epyc-9375f.html> | 2026-10-27, as for AMD-9654: 32 cores, 3.8 / 4.8 GHz, default TDP 320 W, cTDP 320 to 400 W |
| AMD-58002 | AMD, "High Performance Computing (HPC) Tuning Guide for AMD EPYC 9004 Series Processors", publication 58002, revision 1.7, <https://www.amd.com/content/dam/amd/en/documents/epyc-technical-docs/tuning-guides/58002_amd-epyc-9004-tg-hpc.pdf> (also <https://docs.amd.com/api/khub/documents/NgOfoW49HKdzztTeLBbekA/content>) | 2026-10-27, from the docs.amd.com copy (the amd.com URL timed out): section 4.1, page 21 |
| INTEL-6530 | Intel Xeon Gold 6530, ARK SKU 237249, <https://www.intel.com/content/www/us/en/products/sku/237249/intel-xeon-gold-6530-processor-160m-cache-2-10-ghz/specifications.html> | 2026-10-27 |
| INTEL-8260 | Intel Xeon Platinum 8260, ARK SKU 192474, <https://www.intel.com/content/www/us/en/products/sku/192474/intel-xeon-platinum-8260-processor-35-75m-cache-2-40-ghz/specifications.html> | 2026-10-27 |

## SPEC results

| Key | Source | Read |
|---|---|---|
| SPEC-01203 | SPECpower_ssj2008 result 01203, ASUSTeK RS720A-E12-RS12, 2x AMD EPYC 9654, <https://www.spec.org/power_ssj2008/results/res2022q4/power_ssj2008-20221204-01203.txt> | 2026-10-27, full disclosure |
| SPEC-01457 | SPECpower_ssj2008 result 01457, Lenovo ThinkSystem SR645 V3, 2x AMD EPYC 9655, <https://www.spec.org/power_ssj2008/results/res2024q4/power_ssj2008-20240923-01457.txt> | 2026-10-27, full disclosure |
| SPEC-01522 | SPECpower_ssj2008 result 01522, ASUSTeK RS720A-E13-RS8U, 2x AMD EPYC 9965, <https://www.spec.org/power_ssj2008/results/res2025q2/power_ssj2008-20250407-01522.txt> | 2026-10-27, full disclosure |

The [Hardware catalog](Hardware-Catalog#measured-node-curves-specpower_ssj2008) gives each result's overall ssj_ops/watt next to the figures taken from it, taken to be what SPEC requires; SPEC's fair use rules themselves were not read for this wiki. The results index is <https://www.spec.org/power_ssj2008/results/>, and each result's HTML page (for example <https://www.spec.org/power_ssj2008/results/res2022q4/power_ssj2008-20221204-01203.html>) links its full disclosure.

## Vendor specifications: GPUs

| Key | Source | Read |
|---|---|---|
| NV-H100NVL-PB | NVIDIA H100 NVL GPU product brief, PB-11773-001_v01, March 2024, <https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/h100/PB-11773-001_v01.pdf> | 2026-10-27, Table 1 |
| NV-H100PCIE-PB | NVIDIA H100 PCIe GPU product brief, PB-11133-001 (the file at this URL is v02, November 2022), <https://www.nvidia.com/content/dam/en-zz/Solutions/gtcs22/data-center/h100/PB-11133-001_v01.pdf> | 2026-10-27, Table 1 |
| NV-H100 | NVIDIA H100 product page, <https://www.nvidia.com/en-us/data-center/h100/> | 2026-10-27: SXM "Up to 700W (configurable)", NVL "350-400W (configurable)" |
| NV-L40S-PB | NVIDIA L40S GPU Accelerator product brief, PB-11470-001_v02, August 2023, copy hosted by PNY, <https://www.pny.com/File%20Library/Company/Support/product-briefs/data-center-gpus/NVIDIA-L40S-Product-Brief.pdf> | 2026-10-27, Table 1 |
| MLPERF-V40 | MLCommons, MLPerf Inference v4.0 results, NVIDIA closed submission, `closed/NVIDIA/configs/resnet50/Offline/__init__.py`, lines 84-87, <https://github.com/mlcommons/inference_results_v4.0/blob/343c3d2cb03f2ae02b1023a44e4a45ba4b8422ef/closed/NVIDIA/configs/resnet50/Offline/__init__.py> | 2026-10-27 |
| AMD-MI300X-DS | AMD Instinct MI300X data sheet, <https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/data-sheets/amd-instinct-mi300x-data-sheet.pdf> | 2026-10-27, read with curl over HTTP/1.1 (WebFetch timed out): maximum TBP 750 W, 192 GB HBM3 |
| AMD-W7900 | AMD Radeon PRO W7900 product page, <https://www.amd.com/en/products/graphics/workstations/radeon-pro/w7900.html>, and driver page, <https://www.amd.com/en/support/downloads/drivers.html/graphics/radeon-pro/radeon-pro-w7000-series/amd-radeon-pro-w7900.html> | 2026-10-27, product page read with curl over HTTP/1.1 (WebFetch timed out): total board power 295 W, 48 GB GDDR6 |
| INTEL-FLEX170 | Intel Data Center GPU Flex 170, ARK SKU 230019, <https://www.intel.com/content/www/us/en/products/sku/230019/intel-data-center-gpu-flex-170/specifications.html> | 2026-10-27 |
| INTEL-MAX1100 | Intel Data Center GPU Max 1100, ARK SKU 232876, <https://www.intel.com/content/www/us/en/products/sku/232876/intel-data-center-gpu-max-1100/specifications.html> | 2026-10-27 |
| INTEL-MAX1550 | Intel Data Center GPU Max 1550, ARK SKU 232873, <https://www.intel.com/content/www/us/en/products/sku/232873/intel-data-center-gpu-max-1550/specifications.html> | 2026-10-27 |

## Interfaces and kernel

| Key | Source | Read |
|---|---|---|
| NVML | NVIDIA NVML API reference, Device Queries, `nvmlDeviceGetPowerUsage`, <https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlDeviceQueries.html> | 2026-10-27; the page is too long to read whole, the one-second averaging on Ampere and newer except GA100 was read in NVIDIA's reproduction of the same text in the cuda-python NVML bindings documentation |
| NV-SMI | NVIDIA, nvidia-smi documentation, <https://docs.nvidia.com/deploy/nvidia-smi/index.html> | 2026-10-27: `-pl`, `-lgc`, `-rgc`, `-lmc`, `-rmc`, `-ac` |
| LINUX-CPUFREQ | Linux kernel documentation, "CPU Performance Scaling", <https://docs.kernel.org/admin-guide/pm/cpufreq.html> | 2026-10-27 |
| LINUX-INTEL-PSTATE | Linux kernel documentation, "intel_pstate CPU Performance Scaling Driver", <https://docs.kernel.org/admin-guide/pm/intel_pstate.html> | 2026-10-27 |
| LINUX-AMD-PSTATE | Linux kernel documentation, "amd-pstate CPU Performance Scaling Driver", <https://docs.kernel.org/admin-guide/pm/amd-pstate.html> | 2026-10-27 |
| LINUX-POWERCAP | Linux kernel documentation, "Power Capping Framework", <https://docs.kernel.org/power/powercap/powercap.html> | 2026-10-27 |
| LINUX-AMDGPU | Linux kernel documentation, amdgpu "GPU Power/Thermal Controls and Monitoring", <https://docs.kernel.org/gpu/amdgpu/thermal.html> | 2026-10-27 |
| LINUX-SRC | Linux v6.12 source: `drivers/cpufreq/cpufreq_ondemand.c`, `drivers/cpufreq/cpufreq_conservative.c`, `drivers/cpufreq/cpufreq_governor.c`, `drivers/cpufreq/cpufreq.c`, `drivers/cpufreq/intel_pstate.c`, `drivers/cpufreq/amd-pstate.c`, `include/linux/sched/cpufreq.h`, `kernel/Kconfig.hz`, <https://github.com/torvalds/linux/tree/v6.12> | 2026-10-27 and 2026-11-13, the lines cited on [Governors](Governors) |
| LINUX-RAPL-SRC | Linux v6.12 `drivers/powercap/intel_rapl_common.c`, <https://github.com/torvalds/linux/blob/v6.12/drivers/powercap/intel_rapl_common.c> | 2026-10-27, lines 33-95 |
| LINUX-AMDGPU-SRC | Linux v6.17 source: `drivers/gpu/drm/amd/pm/amdgpu_pm.c`, `drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_6_ppt.c` (the MI300 series), <https://github.com/torvalds/linux/tree/v6.17> | 2026-11-13: `amdgpu_pm.c:3246` (`power1_input`, "instantaneous power"); `smu_v13_0_6_ppt.c:1696-1700` and `1734-1736` (current socket power, no average sensor), `1743-1774` (minimum power limit 0) |
| AMDSMI-POWER | AMD SMI library 7.2.0, `amdsmi_power_info_t`, <https://rocm.docs.amd.com/projects/amdsmi/en/docs-7.2.0/doxygen/docBin/html/structamdsmi__power__info__t.html> | 2026-11-13: `current_socket_power` "Current socket power in W, Mi 300+ Series cards"; `average_socket_power` for Navi and MI200 and earlier |

## Papers

| Key | Source | Read |
|---|---|---|
| PHILLY-ATC19 | Myeongjae Jeon, Shivaram Venkataraman, Amar Phanishayee, Junjie Qian, Wencong Xiao, Fan Yang. "Analysis of Large-Scale Multi-Tenant GPU Clusters for DNN Training Workloads", USENIX ATC 2019, <https://www.usenix.org/system/files/atc19-jeon.pdf> | 2026-10-27, Table 3 |
| HELIOS-SC21 | Qinghao Hu, Peng Sun, Shengen Yan, Yonggang Wen, Tianwei Zhang. "Characterization and Prediction of Deep Learning Workloads in Large-Scale GPU Datacenters", SC 2021, author copy <https://tianweiz07.github.io/Papers/21-sc.pdf> | 2026-10-27: median GPU job time, daily submission pattern |
| PATEL-2024 | Pratyush Patel, Esha Choukse, Chaojie Zhang, Íñigo Goiri, Brijesh Warrier, Nithish Mahalingam, Ricardo Bianchini. "Characterizing Power Management Opportunities for LLMs in the Cloud", ASPLOS 2024, <https://www.microsoft.com/en-us/research/wp-content/uploads/2024/03/GPU_Power_ASPLOS_24.pdf> | 2026-10-27, to check a claim of the generator's comment ([GPU power model](GPU-Power-Model#per-family-parameters)) |
| KARIMI-2024 | Ahmad Maroof Karimi, Matthias Maiterth, Woong Shin, Naw Safrin Sattar, Hao Lu, Feiyi Wang. "Exploring the Frontiers of Energy Efficiency using Power Management at System Scale", arXiv 2408.01552, 2024, **preprint**, <https://arxiv.org/abs/2408.01552> | 2026-10-27, Table III(a) |
| MAYR-2026 | Martin Mayr, Sebastian Wind, Lukas Schröder, Mohammadmoein Moradi, Georg Hager, Harald Köstler, Gerhard Wellein. "AI Application Benchmarking: Power-Aware Performance Analysis for Vision and Language Models", arXiv 2603.16164v2, 2026, **preprint**, <https://arxiv.org/abs/2603.16164v2> | 2026-10-27: sections 3.3 and 6; Tables 3 and 4 (MI300X and H100 throughput at power limits) |
| JIANG-2026 | Yiwei Jiang, Sangeeta Chowdhary, Nathaniel Morris, Rutwik Jain, Srilatha Manne, Sam Bayliss (AMD Research). "Power Aware Dynamic Reallocation For Inference", arXiv 2601.12241, 2026, **preprint**, <https://arxiv.org/abs/2601.12241> | 2026-10-27, section 2.2 |
| FINGRAV-2024 | Varsha Singhania, Shaizeen Aga, Mohamed Assem Ibrahim. "FinGraV: Methodology for Fine-Grain GPU Power Visibility and Insights", arXiv 2412.12426v2 (v1 December 2024, v2 March 2025), **preprint**, <https://arxiv.org/abs/2412.12426v2> | 2026-11-13: sections III, IV-A and VI (MI300X power logger, sampling windows) |

## Measurements under power limits

| Key | Source | Read |
|---|---|---|
| MLPERF-INF-V30 | MLCommons, MLPerf Inference v3.0 results, NVIDIA closed division: `closed/NVIDIA/configs/<benchmark>/Offline/__init__.py` (`power_limit` of the MaxQ classes) and `closed/NVIDIA/results/<system>/<benchmark>/Offline/performance/run_1/mlperf_log_summary.txt`, <https://github.com/mlcommons/inference_results_v3.0> | 2026-10-27: H100 PCIe 80GB MaxQ and MaxP pairs |
| MLPERF-INF-V31 | MLCommons, MLPerf Inference v3.1 results, as for v3.0, <https://github.com/mlcommons/inference_results_v3.1> | 2026-10-27: DGX-H100 (H100 SXM 80GB) and H100 PCIe MaxQ and MaxP pairs |
| MLPERF-INF-V40 | MLCommons, MLPerf Inference v4.0 results, as for v3.0, and Fujitsu's `closed/Fujitsu/measurements/CDI_L40Sx8_TRT/stable-diffusion-xl/Offline/power_settings.txt`, <https://github.com/mlcommons/inference_results_v4.0> | 2026-10-27: DGX-H100 MaxQ and MaxP pairs; L40S SDXL at 280 W against MaxP L40S systems |
| SPLITWISE-2024 | Pratyush Patel, Esha Choukse, Chaojie Zhang et al. "Splitwise: Efficient generative LLM inference using phase splitting", ISCA 2024, <https://arxiv.org/abs/2311.18677v2> | 2026-10-27: Fig. 8 (power draw per phase), Fig. 9 (TTFT and TBT under caps of 200 to 700 W on DGX-H100) |
| UJENIYA-2026 | Aditya Ujeniya, Jan Eitzinger, Georg Hager et al. "Architectural Trade-offs in the Energy-Efficient Era: A Comparative Study of power-capping NVIDIA H100 and H200", preprint, <https://arxiv.org/abs/2604.11391v2> | 2026-10-27: Fig. 2a (cuBLAS DGEMM under caps), Fig. 4a (STREAM Triad under caps) |
| AFZAL-2025 | Ayesha Afzal, Anna Kahler, Georg Hager et al. "GROMACS Unplugged: How Power Capping and Frequency Shapes Performance on GPUs", preprint, <https://arxiv.org/abs/2510.06902v1> | 2026-10-27: Fig. 4b (GROMACS on the L40 under caps), Fig. 5b (BabelStream Triad) |
| JACKSON-2023 | Adrian Jackson, Alan Simpson, Andrew Turner. "Emissions and energy efficiency on large-scale high performance computing facilities: ARCHER2 UK national supercomputing service case study", preprint, <https://arxiv.org/abs/2309.05440v1> | 2026-10-27: Table 4 (applications at 2.0 GHz against the default frequency, energy and performance ratios) |
| JELVANI-2025 | Alborz Jelvani, Richard P Martin, Santosh Nagarakatte. "How to Increase Energy Efficiency with a Single Linux Command", preprint, <https://arxiv.org/abs/2506.16046v1> | 2026-10-27: the text on a 120 W RAPL limit against the 150 W default on a Xeon Gold 6242 |
| PATKI-2025 | Patki et al. "A Global Perspective on Supercomputer Power Provisioning", ICS '25, doi 10.1145/3721145.3734532, <https://osti.gov/servlets/purl/2575291> | 2026-10-27: Table 6 (HPL and HPCG on 64 Hawk nodes, uncapped, static and dynamic node caps) |

## Facility

| Key | Source | Read |
|---|---|---|
| TGG-WP49 | The Green Grid, "PUE: A Comprehensive Examination of the Metric", White Paper #49, 2012. Copy hosted by LBNL: <https://datacenters.lbl.gov/sites/default/files/WP49-PUE%20A%20Comprehensive%20Examination%20of%20the%20Metric_v6.pdf> | 2026-10-27, Figure 1 |
| LBL-BUILDINGS | Lawrence Berkeley National Laboratory, Modelica Buildings Library v12.1.0, `Buildings.Applications.DataCenters.DXCooled.Examples`, <https://simulationresearch.lbl.gov/modelica/releases/v12.1.0/help/Buildings_Applications_DataCenters_DXCooled_Examples.html> | 2026-10-27 |
| 80PLUS-PROGRAM | CLEAResult, 80 PLUS program details, <https://www.clearesult.com/80plus/program-details> | 2026-10-27 |
| 80PLUS-RATINGS | CLEAResult, "What do the different PSU (power supply units) ratings mean?", <https://www.clearesult.com/80plus/80plus-psu-ratings-explained> | 2026-10-27, the requirement grids |
| UPTIME-2024 | Uptime Institute, "Uptime Institute Global Data Center Survey 2024", UII Keynote Report 146M, July 2024, <https://datacenter.uptimeinstitute.com/rs/711-RIA-145/images/2024.GlobalDataCenterSurvey.Report.pdf> | 2026-11-13: industry average PUE 1.56 (Figure 2); average typical rack density 8 kW |

## Related work, not yet read

[Related work](Related-Work) cites these. The citations were carried over from the website's Energy-Aware Scheduling page and have not been read for this wiki; no number on any page rests on them.

| Key | Source | Read |
|---|---|---|
| KEPLER-ICPE23 | M. Amaral et al. "Kepler: A Framework for Energy-Efficient Kubernetes Clusters", ACM/SPEC ICPE 2023 | not read |
| RAPL-2010 | H. David, E. Gorbatov, U. R. Hanebutte, R. Khanna, C. Le. "RAPL: Memory Power Estimation and Capping", 2010; the website gave the venue as ISCA, not checked | not read |
| DAYARATHNA-2016 | M. Dayarathna, Y. Wen, R. Fan. "Data Center Energy Consumption Modeling: A Survey", IEEE Communications Surveys & Tutorials 18(1):732-794, 2016 | not read |
| BARROSO-2007 | L. A. Barroso, U. Holzle. "The Case for Energy-Proportional Computing", IEEE Computer 40(12):33-37, 2007 | not read |
| FAN-2007 | X. Fan, W.-D. Weber, L. A. Barroso. "Power Provisioning for a Warehouse-Sized Computer", ISCA 2007 | not read |
| PATEL-2003 | C. D. Patel, C. E. Bash, R. Sharma. "Thermal Considerations in Cooling Large Scale High Compute Density Data Centers", HPCA 2003 per the website, not checked | not read |
| BURNS-2016 | B. Burns, B. Grant, D. Oppenheimer, E. Brewer, J. Wilkes. "Borg, Omega, and Kubernetes", ACM Queue 14(1), 2016 | not read |

## Sources the website cites that this wiki did not check

The website's hardware pages listed these references, numbered R1 to R29. A reference that is the same document as a source above names its key; the others were not read for this wiki, and no number on it rests on them.

| Website key | Source | Same as |
|---|---|---|
| R1 | NVIDIA H100 NVL product brief, <https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/h100/PB-11773-001_v01.pdf> | NV-H100NVL-PB |
| R2 | NVIDIA H100 product page, <https://www.nvidia.com/en-us/data-center/h100/> | NV-H100 |
| R3 | NVIDIA L40S product page, <https://www.nvidia.com/en-us/data-center/l40s/> | |
| R4 | AMD Instinct MI300X data sheet, <https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/data-sheets/amd-instinct-mi300x-data-sheet.pdf> | AMD-MI300X-DS |
| R5 | AMD Radeon PRO W7900 product page, <https://www.amd.com/en/products/graphics/workstations/radeon-pro/w7900.html> | AMD-W7900 |
| R6 to R10 | AMD EPYC 9654, 9534, 9965, 9375F and 9655 product pages | AMD-9654, AMD-9534, AMD-9965, AMD-9375F, AMD-9655 (the website linked the 9005 pages under `5th-generation-epyc/`) |
| R11 | Intel Xeon Gold 6530 specifications, Intel ARK | INTEL-6530 |
| R12, R13 | Linux `amd-pstate` and `intel_pstate` documentation | LINUX-AMD-PSTATE, LINUX-INTEL-PSTATE |
| R14 | NVML API reference, device commands, <https://docs.nvidia.com/deploy/nvml-api/group__nvmlDeviceCommands.html> | |
| R15 | ROCm SMI power-control documentation, <https://rocm.docs.amd.com/projects/rocm_smi_lib/en/docs-6.1.2/doxygen/html/group__PowerCont.html> | |
| R16 | AMD EPYC 9004/8004 CPU Power Management white paper, <https://www.amd.com/content/dam/amd/en/documents/products/processors/server/epyc/epyc-8004-and-9004-series-cpu-power-management-white-paper.pdf> | |
| R17 | Linux `powercap` framework documentation | LINUX-POWERCAP |
| R18 to R20 | SPECpower results 01203, 01457 and 01522 (HTML pages) | SPEC-01203, SPEC-01457, SPEC-01522 |
| R21 | SPECpower_ssj2008 results index, <https://www.spec.org/power_ssj2008/results/> | |
| R22 | Zeus: Understanding and Optimizing GPU Energy Consumption of DNN Training, NSDI 2023, <https://www.usenix.org/system/files/nsdi23-you.pdf> | |
| R23 | MI300X power-cap study, <https://arxiv.org/html/2601.12241v1>, cited by the website for cap settling and slowdown | JIANG-2026 |
| R24 | "GROMACS Unplugged: How Power Capping and Frequency Shapes Performance on GPUs", <https://arxiv.org/pdf/2510.06902> | AFZAL-2025 |
| R25 | "Part-time Power Measurements on GPUs", sampling caveats for `nvidia-smi`-style telemetry, <https://arxiv.org/abs/2502.16242> | |
| R26 | Roofline: an insightful visual performance model for multicore architectures, CACM 2009, <https://dl.acm.org/doi/10.1145/1498765.1498785> | |
| R27 | NVML API reference, energy-consumption function semantics, <https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlDeviceQueries.html> | NVML |
| R28 | Vladimir Ostapenco, Laurent Lefevre, Anne-Cecile Orgerie, Benjamin Fichel. "Exploring RAPL as a Power Capping Leverage for Power-Constrained Infrastructures", ICA3PP 2024, <https://perso.ens-lyon.fr/laurent.lefevre/pdf/ICA3PP2024_Ostapenco_Lefevre.pdf> | |
| R29 | Dan Zhao, Siddharth Samsi, Joseph McDonald, Baolin Li, David Bestor, Michael Jones, Devesh Tiwari, Vijay Gadepally. "Sustainable Supercomputing for AI: GPU Power Capping at HPC Scale", arXiv 2402.18593, 2024, **preprint**, <https://arxiv.org/abs/2402.18593> | |

The website gave the MI300X minimum cap's study as arXiv 2603.16164v1; this wiki read v2 (MAYR-2026).
