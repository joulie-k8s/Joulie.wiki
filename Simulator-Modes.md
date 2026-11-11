# Simulator modes

How the simulator models a node from its labels outside emulate mode, in KWOK mode and in standalone mode: which nodes it models and with what hardware, the facility signals and the fake Prometheus endpoint, the standalone inventory and policy baselines, and what each HTTP endpoint takes and returns. The website pages "KWOK and Standalone Modes" and "Power Simulator" say how to use them. Code references name the symbol first, then its file (see [Home](Home) for which code); the simulator's files are under `simulator/cmd/simulator/`.

In KWOK mode pod placement and pod lifetime stay real in Kubernetes, the one source of truth for where work runs; the simulator only derives each node's hardware state from what runs there.

## Node scope and hardware identity

- **`SIM_NODE_SELECTOR`**: the label selector of the nodes the simulator models. Empty, the default, models every Node; the chart sets `joulie.io/managed=true`.
- **Labels**: the hardware of a node comes from its labels, resolved against the hardware catalogue ([Hardware catalog](Hardware-Catalog)): `joulie.io/hw.cpu-model`, `joulie.io/hw.cpu-sockets`, `joulie.io/hw.gpu-model`, `joulie.io/hw.gpu-count`, and the vendor presence labels `feature.node.kubernetes.io/pci-10de.present=true` (NVIDIA) or `feature.node.kubernetes.io/pci-1002.present=true` (AMD).
- **GPU count**: the controller manager also counts GPUs from GPU feature discovery's `nvidia.com/gpu.count`, from Intel's `gpu.intel.com/device.count` and from the node's GPU resources, MIG devices and shared replicas included (website page "GPUs", "Shared and partitioned GPUs").
- **CPU model**: the first label set of `joulie.io/hw.cpu-model` and `feature.node.kubernetes.io/cpu-model.name`.
- **GPU model**: `joulie.io/hw.gpu-model`, else the first set of the controller manager's default `GPU_PRODUCT_LABEL_KEYS`, in its order: `joulie.io/gpu.product`, `nvidia.com/gpu.product` (without GPU feature discovery's `-MIG-<profile>` and `-SHARED` suffixes), `amd.com/gpu.product-name`, `beta.amd.com/gpu.product-name`, `amd.com/gpu.product`, `gpu.intel.com/product`, `amd.com/gpu.family`.
- **`SIM_HARDWARE_CATALOG_PATH`**: a hardware catalogue YAML that replaces the one embedded in the binary; empty means the embedded one. The chart points it at the file the `joulie-simulator-hardware-catalog` ConfigMap mounts, and an empty file loads no catalogue, so clear the path (`--set env.SIM_HARDWARE_CATALOG_PATH=`) when that ConfigMap is empty.
- **`SIM_NODE_CLASS_CONFIG`**: a YAML file of label-matched classes that override model parameters per node, for a scenario or a calibration tweak.

## Facility model

The simulator models three facility signals, which the controller manager reads into `NodeTwin.status` and the scheduler extender scores with:

| Signal | Description |
|---|---|
| PSU stress | Fraction of node PSU capacity in use: `nodeP / psuCapacityW * 100` |
| Cooling stress | Thermal load proxy from CPU and GPU junction temperatures relative to throttle thresholds |
| PUE proxy | Per-tick estimate: `(IT load + cooling overhead) / IT load` |

They are exported as Prometheus metrics (`joulie_sim_facility_*`) and through `/state/{node}`. The outdoor ambient temperature follows a sine around `SIM_FACILITY_AMBIENT_TEMP_C` ([Cooling and PUE](Cooling-and-PUE#the-simulated-facility)).

The `joulie_sim_facility_*` gauges update every `SIM_PHYSICS_TICK` in KWOK mode without a trace, every workload tick (`SIM_WORKLOAD_TICK`) with a legacy trace, every emulator tick (`SIM_EMULATE_TICK`) in emulate mode, and every virtual step (`SIM_SA_DT`) in standalone mode.

## Fake Prometheus query endpoint

`/api/v1/query` (`handleFakePrometheusQuery`, `otel_inputs.go`) answers facility queries in the Prometheus instant-query format, so the controller manager's facility poller can read the simulator with no Prometheus: set `FACILITY_PROMETHEUS_ADDRESS` to the simulator's URL and `ENABLE_FACILITY_METRICS=true`. A query that names a metric of the controller manager's facility presets is answered as that input, whatever the rest of the query (`facilityQueryInput`, `otel_inputs.go`): the `otel` preset (the default) under all four `PROMETHEUS_NAME_TRANSLATION` strategies, and the deprecated `legacy` preset.

| Facility input | Names it answers | Value |
|---|---|---|
| outdoor ambient temperature | `joulie_facility_ambient_temperature_celsius` and its spellings under the other strategies, `datacenter_ambient_temperature_celsius` | Sinusoidal ambient temperature |
| IT power | `joulie_facility_it_energy_joules_total`, `joulie_facility_it_power_watts` and their spellings, `datacenter_total_it_power_watts` | Sum of all simulated node power |
| cooling power | `joulie_facility_cooling_energy_joules_total`, `joulie_facility_cooling_power_watts` and their spellings, `datacenter_cooling_power_watts` | Derived from IT power and PUE |
| cooling zone ambient, rack power, node inlet | `joulie_cooling_zone_ambient_temperature_celsius`, `joulie_rack_energy_joules_total`, `joulie_rack_power_watts`, `hw_host_ambient_temperature_celsius` and their spellings | An empty vector: this model has no cooling zones, racks or inlet sensors, so the controller manager logs `no_data` for them once and falls back to the outdoor ambient |

A query that names none of these falls back to matching words (`facilityMetricValue`, `otel_inputs.go`): one containing `ambient` and `temp`, `it_power`, `cooling` and `power`, or `pue` returns that gauge (the last one the simulated PUE), and any other query an empty vector. The answer is always one series without labels, so a custom `FACILITY_*_QUERY` that groups by a key label reads nothing.

Emulate mode does not serve this endpoint: it exports the facility as OpenTelemetry metrics to a real Prometheus.

## Workload traces outside emulate mode

`SIM_WORKLOAD_TRACE_PATH` replays a trace from startup with the legacy engine: the simulator loads the `type=job` records, creates one pod per job at its submit offset, advances each job's work every tick, and deletes the pod when the work is done. A cap or a frequency limit on the node slows the job, so completion times show what the policy costs ([Simulator time and work](Simulator-Time-and-Work#two-engines)). `simulator/cmd/workloadgen` generates synthetic traces ([Workload generation](Workload-Generation)); `simulator/cmd/traceextract` normalizes other JSONL into the trace schema.

## Standalone mode

`SIM_STANDALONE=true` (`runStandalone`, `standalone.go`) runs without Kubernetes: the simulator places the jobs of a trace and runs the policy baselines itself, in simulated time, as fast as the CPU allows. It needs `SIM_STANDALONE_INVENTORY` (the nodes) and `SIM_WORKLOAD_TRACE_PATH`. `SIM_STANDALONE_BASELINE` picks the policy: `A` (no Joulie, every node at full power, the default), `B` (static partition) or `C` (queue-aware) (`applyPowerPolicy`, `standalone.go`). `SIM_SA_DT` (default 5) is the simulated seconds per tick, and `timeseries.csv` in `SIM_DEBUG_PERSIST_DIR` records the run. `scripts/standalone_sweep.py` runs the baselines over an experiment configuration.

| Variable | Default | Effect |
|---|---|---|
| `SIM_SA_CPU_ECO_PCT` | `60` | Eco CPU frequency scale, in percent; on a profile node with a writable PL1, the eco CPU power cap as a share of the PL1 maximum; on a legacy CPU-only node whose CPU the catalog knows, the eco CPU power cap as a share of the catalog range, as the agent resolves it |
| `SIM_SA_GPU_ECO_PCT` | `70` | Eco GPU cap, in percent of the maximum |
| `SIM_SA_HP_FRAC` | `0.30` | Baseline B: fraction of performance nodes |
| `SIM_SA_HP_BASE_FRAC`, `SIM_SA_HP_MIN`, `SIM_SA_HP_MAX` | `0.30`, `1`, `25` | Baseline C: base fraction and bounds of the performance nodes |
| `SIM_SA_PERF_PER_HP_NODE` | `10` | Baseline C: performance pods per performance node |
| `SIM_SA_RECONCILE_INTERVAL` | `300` | Baseline C: simulated seconds between policy decisions |
| `SIM_SA_SUBSTEP` | `SIM_SA_DT` | Longest physics substep ([Simulator time and work](Simulator-Time-and-Work#two-clocks)) |

### The inventory

The inventory's `nodes` list describes the cluster (`loadInventory`, `standalone.go`). Each entry gives `node_name` (one node) or `node_name_prefix` and `replicas` (nodes `<prefix>-0`, `<prefix>-1`, and so on), and then either hardware keys or a `profile`:

```yaml
nodes:
  # Hardware keys: the model comes from the labels, as for a Kubernetes node.
  - node_name_prefix: gpu
    replicas: 4
    vendor: nvidia
    product: NVIDIA H100 NVL
    cpu: INTEL(R) XEON(R) GOLD 6530
    cpu_sockets: 2
    cpu_cores: 64
    memory_gib: 1024
    gpu_count: 8
    gpu_min_cap_watts: 200
    gpu_max_cap_watts: 400
  # Profile: the hardware of an emulate-mode profile.
  - node_name_prefix: rapl
    replicas: 8
    profile: intel-xeon-2s-rapl
```

**Hardware keys.** The simulator turns the keys into node labels (`joulie.io/hw.cpu-model`, `joulie.io/hw.gpu-model`, the CPU and GPU counts) and resolves the model from them as it does for a Kubernetes node: each value comes from the matching `SIM_NODE_CLASS_CONFIG` class, else the environment, else the hardware catalogue, else the built-in constant. `gpu_min_cap_watts` and `gpu_max_cap_watts`, when above 0, then set the node's GPU board power range (`withInventoryGPUCaps`, `standalone.go`). A maximum below the resolved minimum lowers the minimum to it; a minimum above the maximum stops the run.

**Profiles.** `profile` names an hwemu profile: a builtin one (`simulator/pkg/hwemu/profiles/`) or a local one in `SIM_PROFILES_DIR`. The hardware keys must then stay unset, and an unknown name stops the run with the list of known ones. The node gets the labels of the Node a real node of the profile registers as, plus `type=kwok`, `joulie.io/managed=true`, `joulie.io/node-name`, and `joulie.io/hw.cpu-cores` and `joulie.io/hw.gpu-count` from the profile's logical CPUs and GPUs (`profileInventoryNode`, `standalone.go`). Its model is the profile's, whatever `SIM_NODE_SELECTOR`, the node classes and the catalogue say:

| Model value | From the profile |
|---|---|
| idle and peak CPU power | sockets x `physics.cpu.idlePkgW` and sockets x `physics.cpu.maxPkgW`; a `catalog-curve` CPU runs the catalogue's two-socket curve scaled by sockets/2 |
| frequency range and knee | `cpuinfoMinKHz` and `cpuinfoMaxKHz` of `cpufreq`; knee x the maximum |
| CPU cap range and default | the sum over the packages of the PL1 (`long_term`) maximum and limit, else of the HSMP caps; a node with neither is capped at its peak, which never binds; the minimum is 1 W |
| CPU cap settling time | the PL1 time window, or `physics.rapl.settleTau` when it is a duration, or `physics.hsmp.settleTauMS` |
| GPU range | `gpus.limits.minW` (1 W when it is 0) to `physics.gpu.naturalMaxW` |
| thermal throttling | off, as in emulate mode |

A profile with no CPU package power (`maxPkgW` 0, such as `vm-no-powercap`), one with an `intel-rapl-mmio` control type, and one whose `naturalMaxW` differs from `gpus.limits.maxW` stop the run: this model has one CPU cap and one GPU maximum per node.

### Eco nodes

Under baselines B and C an eco node gets the eco GPU cap on its GPUs. Its CPU:

- on a GPU node runs as on a performance node, as the controller manager plans it;
- on a CPU-only profile node with a PL1 the agent can write gets a CPU power cap of `SIM_SA_CPU_ECO_PCT` of its PL1 maximum, as the agent writes one: 60 % of 2 x 165 W is 198 W on `intel-xeon-2s-rapl`;
- on a CPU-only legacy node whose CPU the catalog knows gets the watt cap its pool agent sends over HTTP: `SIM_SA_CPU_ECO_PCT` of the catalog range, sockets x the TDP, clamped up to sockets x the low end of the cTDP range or 0.55 x TDP ([CPU power model](CPU-Power-Model#the-cap-range-and-the-055-x-tdp-floor)): 60 % on 2 x EPYC 9654 is 640 W. The same node in performance, or draining, gets the top of that range, 720 W, the cap the agent sends for 100 %, where a node whose power curve peaks above its TDP is held (`perfCPUCapW`, `standalone.go`);
- on every other node, HSMP profiles and CPUs the catalog does not know included, since the agent then has no watt cap to send, runs at the frequency scale `SIM_SA_CPU_ECO_PCT`.

## Node state and controls

A modelled node keeps, between physics steps:

- CPU: target and applied cap, utilization, effective frequency scale, throttle target and current, saturation flag, instantaneous and averaged power, temperature and thermal-throttle fraction.
- GPU: per-device cap and target, per-device instantaneous and averaged power, per-device temperature and thermal-throttle fraction, aggregate utilization, effective performance multiplier.
- Workload inputs aggregated from the running jobs: `memoryIntensity`, `ioIntensity`, `cpuFeedIntensity` ([Simulator time and work](Simulator-Time-and-Work#coupling-with-the-hardware-model)).

`POST /control/{node}` (`handleControl`, `main.go`) takes `rapl.set_power_cap_watts`, `dvfs.set_throttle_pct` and `gpu.set_power_cap_watts`, and returns `result=applied|blocked|error`. The `capWatts` of `rapl.set_power_cap_watts` caps the node's CPU power as a whole, and each socket shows an even share of it, at most `cpuSocketCapMaxW`. A cap below `SIM_RAPL_CAP_MIN_W` is refused with an error, and a cap the CPU cannot reach holds it at its lowest-frequency power ([CPU power model](CPU-Power-Model#the-cap-range-and-the-055-x-tdp-floor)). A GPU cap below the board's minimum power is refused the same way. An agent controlling the node over HTTP resolves a percent CPU cap against the range of the hardware catalog for the node's CPU times the socket count (`hwinv.CPUOfficialSpec.SocketCapRangeW`: per socket 0.55 x TDP to TDP). An emulated node answers 409: its limits are written to its files.

## HTTP API

The simulator listens on `SIM_ADDR` (default `127.0.0.1:18080`, and `:18080` in a pod), with no authentication. Detail beyond the website's endpoint table:

- **`GET /otlp/telemetry/{node}`** (`handleOTLPTelemetry`, `otel_inputs.go`): one OTLP JSON `ExportMetricsServiceRequest`, the HTTP input format that the agent's and the controller manager's `http` sources read. Its resource carries `k8s.node.name`. It holds `hw.power` gauges for the CPU (`hw.id=cpu`, `hw.type=cpu`) and for each GPU (`hw.id=gpu<index>`, `hw.type=gpu`, `hw.name` the product), and `hw.host.power` (`hw.id=host`) for their sum. The values are the averaged powers, or the instantaneous ones while the average is still 0, unrounded. An emulated node answers instead with its part of the emulate-mode export: energy counters and power gauges per CPU package, DRAM zone and GPU.
- **`GET /telemetry/{node}`** (`handleTelemetry`, `main.go`): the same OTLP JSON. `?format=legacy` serves the deprecated legacy JSON until v0.4.0, with one warning per process; `?format=otlp` asks for the default, and any other `format` answers 400. The legacy JSON exposes the averaged and the instantaneous power side by side, which the OTLP document does not:
  - top level: `packagePowerWatts` (exported averaged node power), `instantPackagePowerWatts` (instantaneous node power used by the model);
  - CPU: `cpu.packagePowerWatts`, `cpu.instantPowerWatts`, `cpu.utilization`, `cpu.memoryIntensity`, `cpu.ioIntensity`, `cpu.freqScale`, `cpu.temperatureC`, `cpu.thermalThrottlePct`;
  - GPU: `gpu.powerWattsTotal`, `gpu.avgPowerWattsTotal`, `gpu.utilization`, `gpu.memoryIntensity`, `gpu.cpuFeedIntensity`, `gpu.capWattsPerGpuApplied`, `gpu.capWattsPerGpuTarget`, `gpu.devices[]`.
- **`GET /state/{node}`** (`handleState`, `main.go`): the current internal node state, with `simTime`; for an emulated node `{node, emulated: true, snapshot}`.
- **`GET /readyz`**: emulate mode only; 503 until the first snapshot is published, then 200, so every node tree exists.
- **`GET /debug/nodes`**: node selection, matched node class, resolved model hints and current state of every node.
- **`GET /debug/jobs`**: the jobs of the trace replayed from startup (`SIM_WORKLOAD_TRACE_PATH` outside emulate mode), unfinished first: class, node, requested CPUs and GPUs, work total and remaining, and seconds without progress. `{"count": 0, "jobs": []}` without such a trace.
- **`GET /debug/events`**: recent telemetry and control events, newest last, at most `SIM_DEBUG_EVENT_LIMIT` (default 200).
- **`GET /debug/energy`**: integrated simulated energy per node and for the cluster.
- **`GET /debug/timeseries`**: `timeseries.csv` from `SIM_DEBUG_PERSIST_DIR`: one row per sample with IT, CPU, GPU, cooling and facility power, PUE, ambient temperature, cluster CPU and GPU utilization, active nodes, running pods and cumulative energy. 404 when `SIM_DEBUG_PERSIST_DIR` is empty.
- **`GET /debug/emulate`**: emulate mode only; the latest snapshot of every emulated node (host, each CPU package, DRAM zone and GPU with power, energy, limits and speeds) and of the facility, the values every export is computed from.
