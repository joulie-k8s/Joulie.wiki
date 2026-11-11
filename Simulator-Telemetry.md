# Simulator telemetry

The rules behind what the simulator exports: why points carry the time they carry, what each resource and component is, which readings a producer may emit and how counters survive a restart, what each event means, where a workload run writes its records, and how each compatibility exporter maps the emulated hardware onto a real exporter's series. The website page "Simulator Metrics" (https://joulie-k8s.github.io/Joulie/main/docs/simulator/metrics/) lists every name, unit, instrument and Prometheus spelling. The names are spelled once in `pkg/otel/semconv` and their Prometheus spellings computed by `pkg/otel/promname`; the export is `simulator/pkg/telemetry` and `pkg/otel/otlpjson`, the compatibility exporters `simulator/pkg/compat` (see [Home](Home) for which code).

## The simulator's own Prometheus series

- Prometheus metrics capture online simulator state and request/control behavior.
- Integrated node/cluster energy totals of the label-modelled nodes are exposed through `/debug/energy` (JSON), not as Prometheus time series. Emulated nodes export their energy as OpenTelemetry counters (below).
- Thermal state and averaged versus instantaneous power are not Prometheus gauges: fields such as `instantPackagePowerWatts`, `cpu.temperatureC`, `cpu.thermalThrottlePct` and per-device GPU averaged power are in the legacy JSON of `/telemetry/{node}?format=legacy` (until v0.4.0) and in `/debug/nodes`.

## OpenTelemetry export

The names follow the OpenTelemetry semantic conventions v1.44.0, and every resource and scope carries `schemaUrl: https://opentelemetry.io/schemas/1.44.0`. Every `hw.*` name is at Development stability upstream and may be renamed there; the pin makes such a rename a deliberate change in Joulie. Names no convention covers use the prefix `joulie.`. Points are cumulative, so Prometheus accepts them without `otlp-deltatocumulative`. Every pushed point carries the time of the export that sends it, with the values of the newest emulation step, as an OpenTelemetry SDK's periodic reader stamps the time it collects; a step that has not changed since the last export is sent again at the later time, and counters keep their ledger's start as `startTimeUnixNano`. A point stamped with the step's time would reach Prometheus up to a step old, and `rate()` would read low (see the [pitfalls](https://joulie-k8s.github.io/Joulie/main/docs/architecture/telemetry/#pitfalls)). The per-node `/otlp/telemetry/{node}` route keeps the step's time instead, because its reader derives power from the change between two reads. How they are sent is described under [Simulator telemetry export](https://joulie-k8s.github.io/Joulie/main/docs/getting-started/05-configuration-reference/#simulator-telemetry-export).

The facility is a resource of its own, with `service.instance.id` `facility` and `k8s.cluster.name`. `OTEL_RESOURCE_ATTRIBUTES` adds attributes but never overrides `service.instance.id`, `k8s.node.name` or `host.name`. In Prometheus a node's series get `job="joulie/joulie-simulator"` and `instance="<node>"`; that is a convenience of the default setup, not part of the contract, so select nodes by `k8s_node_name`.

### What some metrics carry

- `hw.host.ambient_temperature`: emitted for a measured host: the inlet, which is its cooling zone's temperature.
- `hw.gpu.io`: emitted for GPUs, on the `peer` path only: the bytes a GPU received from and sent to the other GPUs of its node. The emulator models no host or network interface bytes, so `host` and `nic` have no point. The counters come from the node's ledger and start at its start.
- `joulie.hw.gpu.speed`: emitted for GPUs with a clock model, every GPU of the builtin profiles: `graphics` and `memory` on NVIDIA, plus `fabric` and `soc` on an AMD family whose profile has fclk and socclk tables.
- `joulie.hw.gpu.speed.limit`: emitted for the GPUs and domains of `joulie.hw.gpu.speed`: `max` is the domain's hardware maximum (the top of its `pp_dpm_*` table, NVML's maximum clock), `throttled` the maximum in effect, the clock a busy GPU reaches under the present performance level, overdrive range or clock lock (on NVIDIA at most the sustained maximum).
- `joulie.hw.governor`: emitted for CPU packages and GPUs with a governor state: 1 for the state, and 0 for the state the component was in before, sent with every export until the state changes again and dropped by a simulator restart. `joulie.hw.governor.preset` is the preset `pkg/governor` maps the native state back to, empty when no single preset does ([Preset names](https://joulie-k8s.github.io/Joulie/main/docs/hardware/hardware-modeling/#preset-names)).
- `joulie.facility.pue`: emitted for the facility; for dashboards, since the controller manager derives PUE itself.

## Producer rules

- Whole-host energy is reported only as `hw.host.energy`, never as `hw.energy`, so a sum over `hw.energy` never counts the host twice. `hw.host.*` points carry no `hw.type`.
- One `cpu` component per package. RAPL core, uncore and psys zones are never `cpu`. DRAM is `memory`; Joulie does not count it as node power.
- Host power is the packages, the DRAM zones, the platform remainder and the GPUs together. Power supply losses are not included.
- Only readings a real collector could measure are emitted: package and DRAM `energy_uj`, NVML total energy, amdgpu power. A node whose profile is a virtual machine gets no `hw.*` metric at all, and a CPU without a DRAM zone gets no `memory` component.
- Exported counters never decrease, not even across a simulator restart: they continue from a ledger kept in the tree root, the GPU bytes of `hw.gpu.io` as well as the energies. The ledger is rewritten each tick, in place and whole up to 2 KB, by rename above, so a killed simulator leaves the last whole tick. While the simulator is down no energy accrues, so a restart shows as a gap in the rate, never as a reset. A counter's start time is the ledger's start.

## Events

Events are OpenTelemetry log records with an `eventName`. `timeUnixNano` is when the change happened in the emulated node, `observedTimeUnixNano` when the simulator emitted it. The body is only a display string; read the attributes. A record is emitted on its node's resource, so the node is not an attribute.

They are always appended to `events.jsonl` in `SIM_OTEL_FILE_DIR`, one `LogsData` object per line, and pushed only when a logs endpoint is set. `/debug/events` and `events.ndjson` in `SIM_DEBUG_PERSIST_DIR` use the simulator's own JSON instead.

`joulie.sim.outcome` is the emulator's own name for what happened to the write, such as `accepted`, `clamped`, `rejected` or `reset-persistence-off`. `restored` means a file only the emulator writes was overwritten and put back. `einval`, `eopnotsupp`, `ebusy` and `enodata` mean the real driver refuses the value with that errno (outcome `rejected`): with plain files the write itself succeeds and the emulator reverts the value at its next step, and in [FUSE mode](https://joulie-k8s.github.io/Joulie/main/docs/simulator/emulate-mode/#fuse-mode) the write fails with that errno, as on the host. Either way the event comes with the next step. Among others, `einval` comes from an unknown governor or EPP word and an out-of-range amdgpu `power1_cap`, `ebusy` from a non-zero EPP under the performance governor, and `enodata` from any write to the limit or time window of a locked or disabled RAPL constraint.

## Workload run and scenario records

A v1 workload run in emulate mode writes the `joulie.sim.*` names below to its run directory, `<SIM_RUNS_DIR>/<runId>/otlp/` (`simulator.metrics.jsonl`, a cumulative snapshot every `SIM_OTLP_FILE_INTERVAL` and one at the end; `simulator.logs.jsonl`, the run's and its jobs' events, with copies of the emulated nodes' hardware events). The scenario runner writes the `joulie.capture.*` and `joulie.scenario.*` names to `harness.metrics.jsonl` and `harness.logs.jsonl` next to them. Both are OTLP JSON Lines, one `MetricsData` or `LogsData` object per line, in the format of the OpenTelemetry Collector's file exporter; neither is pushed to the OTLP endpoint, and the `joulie_sim_*` Prometheus series above are a different set. Every resource of a run carries `joulie.sim.run.id`. See [Workload Scenarios](https://joulie-k8s.github.io/Joulie/main/docs/simulator/scenarios/).

## Compatibility exporters

`SIM_EXPORTERS` turns on exporters that reproduce the Prometheus format of a pinned release of a real exporter, at `/exporters/<name>/metrics`. They are computed from the same counters the agent and the fake GPU tools read, so a query written for the real exporter reads the emulated nodes. They exist to test Joulie's `kepler` and `kepler-legacy` input presets and Collector bridges; the OpenTelemetry export above is the default. With the chart, the ServiceMonitor scrapes each listed exporter with `honorLabels: false`.

The exporters keep their counters in memory, so they restart from zero with the simulator, as the real exporters do. Counters that are hardware counters upstream report the emulated hardware's own, which continue across a restart: the Kepler 0.12 totals the zones' `energy_uj`, the DCGM energy the GPU's device counter, the AMD GPU energy its ledger.

### kepler-0.7

Reproduces Kepler v0.7.12 (the same schema through 0.9.0). Series: `kepler_node_{package,core,uncore,dram,other,gpu,platform}_joules_total{package, instance, mode}` with the constant label `source`.

One series per socket, `mode` `dynamic` and `idle`, so each node has two `platform` series. `instance` is the node name; scraped with `honor_labels: false` it becomes `exported_instance`. GPU series for NVIDIA GPUs only, `source="NVML"`; the others `source="rapl-sysfs"`. `platform` is the host energy, and `other` the platform energy not counted in package, DRAM and GPU. Idle and dynamic split as upstream: each series keeps the power of its lowest-load interval as the idle power of every later interval, and dynamic is the rest; an interval that measured less gets dynamic 0 and the full recorded idle, so under a cap that holds a package below that idle the two modes add up to more than it draws ([`kepler-legacy` under a cap](https://joulie-k8s.github.io/Joulie/main/docs/architecture/telemetry/#the-queries)). Beside the families, a counter of the simulator's own, never Kepler's, holds that difference per node and family ([Emulate mode and export metrics](https://joulie-k8s.github.io/Joulie/main/docs/simulator/metrics/#emulate-mode-and-export-metrics)). A node without RAPL emits nothing.

### kepler-0.12

Reproduces Kepler v0.12.0. Series: `kepler_node_cpu_{joules_total,watts}` and `kepler_node_cpu_{active,idle}_{joules_total,watts}` with `zone`, `path` and the constant label `node_name`; for NVIDIA GPUs `kepler_node_gpu_{,active_,idle_}{joules_total,watts}` with `gpu`, `gpu_uuid`, `gpu_name`, `vendor`.

The zones are the RAPL zones of the node's tree, named as Kepler names them: the socket index is stripped, so the packages of a 2-socket node are one zone `package` with `path="aggregated-package"`, while a die zone `package-N-die-M` keeps its name. `kepler_node_cpu_joules_total` is the zone's `energy_uj` and wraps at `max_energy_range_uj`, as upstream; the active and idle counters never wrap. Active energy is the node's CPU usage share; the first read of a node counts the whole counter as idle, at 0 W. The GPU series are served only with `SIM_KEPLER012_GPU=true`, as Kepler serves them only with its experimental GPU option. A node whose tree has no RAPL zone emits nothing, GPUs included.

### dcgm-4.8.4

Reproduces dcgm-exporter 4.8.4. Series: `DCGM_FI_DEV_POWER_USAGE` (W), `DCGM_FI_DEV_TOTAL_ENERGY_CONSUMPTION` (mJ), `DCGM_FI_DEV_GPU_UTIL` (%) per NVIDIA GPU.

Labels `gpu`, `UUID`, `pci_bus_id`, `device=nvidia<i>`, `modelName`, `hostname` (`Hostname` with `SIM_DCGM_HOSTNAME_LABEL`, as releases up to 4.8.2 spell it) and `DCGM_FI_DRIVER_VERSION`. The energy is the GPU's NVML total energy counter.

### amd-dme-1.5.2

Reproduces ROCm device-metrics-exporter v1.5.2. Series: `gpu_package_power` and `gpu_power_usage` (whole W), `gpu_energy_consumed` (uJ), `gpu_gfx_activity` (%) per AMD GPU, all typed gauge as upstream does.

The fourteen labels upstream always sets: `gpu_id` (the index), `hostname` (the node), `card_model` (the product name here), `serial_number` (synthetic, stable per node and index), `gpu_partition_id="0"`, `gpu_compute_partition_type="spx"`, `gpu_memory_partition_type="nps1"`, `deployment_mode="baremetal"`, and `pod`, `namespace`, `container`, `job_id`, `job_user`, `job_partition`, which stay empty. The energy is the GPU's energy ledger. A power or energy reading of 0, or of a GPU without a power sensor, is left out, as upstream exports nothing for a field it reads as 0. Upstream has no power cap metric at v1.5.2, so none is served.
