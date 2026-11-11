# Telemetry inputs

How Joulie reads its measured inputs and sends its control intents: the agent's telemetry and control backends, the HTTP formats, the OpenTelemetry contract the controller manager reads from Prometheus, the queries its presets run, why they are written as they are, the grid carbon intensity input, and the diagnostics. The website's [Input Telemetry and Actuation Interfaces](https://joulie-k8s.github.io/Joulie/main/docs/architecture/telemetry/) page holds the tables users configure from (the contract, the name translation strategies, the Prometheus settings) and a symptom-and-fix table of the pitfalls below. Code references name the symbol first, then its file (see [Home](Home) for which code).

## Why backends are routed by environment

Joulie runs the same control logic on real hardware clusters and on simulator or KWOK clusters, so the agent and the controller manager depend on provider interfaces, not directly on sysfs or on the simulator's HTTP shape. Environment variables on the agent choose which telemetry backend it reads and which control backend it writes. `NodeHardware` defines the discovered node capability, `NodeTwin.spec` the target, and the agent's environment the wiring. Backend configuration carries no hardware identity: it routes to host interfaces or to an HTTP endpoint, and does not substitute for `NodeHardware` ([CRD contracts](CRD-Contracts#backend-selection)).

Telemetry input comes from `host` (real node interfaces), `http` (an endpoint serving the [HTTP input format](#http-input-format), such as the simulator) or `none`. Cluster-level inputs come from Prometheus and are read by the controller manager, not the agent. The website states as a design goal that quality handling distinguish `fresh`, `stale` and `missing` samples, so a policy can degrade safely.

Control outputs go to `host` (RAPL and cpufreq files, the GPU tools and sysfs files of [Agent control](Agent-Control)), `http` (intents sent to the simulator) or `none`. The result of each is `applied`, `blocked`, `error`, or `none` when no intent was selected for that control path, which lets desired and applied state be audited.

## Control intents

CPU:

- `rapl.set_power_cap_watts`, with `capWatts` the node's CPU total; the simulator splits it evenly over the sockets.
- `dvfs.set_throttle_pct`, with `throttlePct` from 0 to 100, normalized to stay portable across heterogeneous CPUs; backend-specific frequency writes are implementation details.

A percent CPU cap reaches an HTTP backend as `rapl.set_power_cap_watts` when the agent knows a range to resolve it against: the node's RAPL files, else the hardware catalog's range for the node's CPU ([Agent control](Agent-Control#cpu-cap)). Without one, or with `TELEMETRY_CPU_CONTROL_MODE=dvfs`, it goes as `dvfs.set_throttle_pct`. So does a percent cap whose `rapl.set_power_cap_watts` the backend refuses. A backend keeps the throttle beside the watt cap, so after the first watt cap it accepts, and after each throttle the agent sends, the agent sends `dvfs.set_throttle_pct` with `throttlePct` 0 once.

GPU: `gpu.set_power_cap_watts` with `capWattsPerGpu`. The node-level intent is translated to per-device enforcement, the same cap on every GPU of the node, and the result (`applied`, `blocked`, `error`) is reported in `NodeTwin.status.controlStatus.gpu`.

## HTTP endpoints

Telemetry:

- `GET /otlp/telemetry/{node}`: one OTLP JSON document, the [HTTP input format](#http-input-format). `TELEMETRY_CPU_HTTP_ENDPOINT` and `NODE_POWER_HTTP_ENDPOINT` point here.
- `GET /telemetry/{node}`: the same OTLP JSON document by default (`?format=otlp` asks for it explicitly).
- `GET /telemetry/{node}?format=legacy`: the legacy JSON below. It is deprecated and removed in v0.4.0, and the simulator logs one warning per process when it is read. The agent and the controller manager still read the legacy JSON, with a warning, until v0.4.0. Any other `format` is refused with 400.

Control: `POST /control/{node}`, for example

```json
{
  "node": "worker-01",
  "action": "dvfs.set_throttle_pct",
  "throttlePct": 20,
  "ts": "2026-02-27T00:00:00Z"
}
```

The response holds `result` (`applied`, `blocked`, `error`), `message` and `state`, a best-effort post-state.

### Legacy payload

The minimal legacy payloads are `{ "packagePowerWatts": 245.3 }` and `{ "cpu": { "packagePowerWatts": 245.3 } }`. The agent and the controller manager both take the first positive of `packagePowerWatts` and `cpu.packagePowerWatts` as the power of a legacy payload, whatever `NODE_POWER_SCOPE` says; with neither positive there is no reading. What `packagePowerWatts` holds is the producer's choice: the simulator puts the CPU packages and GPUs there, and the packages alone under `cpu`.

The simulator's legacy payload carries more optional fields, additive observability rather than a replacement for the minimal contract:

| Level | Fields |
|---|---|
| top | `packagePowerWatts`, `instantPackagePowerWatts` |
| `cpu` | `packagePowerWatts`, `instantPowerWatts`, `utilization`, `memoryIntensity`, `ioIntensity`, `freqScale`, `temperatureC`, `thermalThrottlePct` |
| `gpu` | `powerWattsTotal`, `avgPowerWattsTotal`, `utilization`, `memoryIntensity`, `cpuFeedIntensity`, `devices` |

### HTTP input format

The agent (`TELEMETRY_CPU_SOURCE=http`) and the controller manager (`NODE_POWER_SOURCE=http`) read the same format: one OTLP JSON `ExportMetricsServiceRequest` per GET of the endpoint, with `{node}` replaced by the node name. It is the protobuf JSON mapping of OTLP: lowerCamelCase keys, 64-bit integers as decimal strings, integer enums. A body with a top-level `resourceMetrics` key is OTLP; any other body is read as the legacy JSON, with one deprecation warning. An answer longer than 8 MiB is an error (for the controller manager, `source: http-error`).

- **Node filter.** A resource that carries `k8s.node.name` is read only when it names the node. A resource without it is always read, since an endpoint that serves one node need not name it.
- **Power per component**, a component being one `(hw.type, hw.id)`:
  - from a cumulative `hw.energy` series: the energy difference to the previous point over the difference of their `timeUnixNano`, the producer's clock. A decrease or a new `startTimeUnixNano` is a reset, and an interval longer than the rate window (`PROMETHEUS_RATE_WINDOW` for the controller manager, 5 minutes for the agent) is too long; either interval is dropped and the series warms up again;
  - from a delta `hw.energy` point: its value over its own interval;
  - otherwise, and while its energy series warms up, from the `hw.power` gauge, as `rate(energy) or power` does in PromQL;
  - duplicates of one component count once, with their maximum.
- **Sum.** The agent sums the `hw.type=cpu` components. The controller manager sums `cpu` and `gpu`, or reads `hw.host.energy` and `hw.host.power` as one component under `NODE_POWER_SCOPE=host`.
- **Warm-up.** A reading is unavailable while a selected component has only an energy series without a rate and no power gauge: its first point, or its first after a reset. The controller manager then writes 0 W with `source: http` for that reconcile.

A minimal document for node `worker-01` with one CPU package:

```json
{"resourceMetrics": [{
  "resource": {"attributes": [
    {"key": "k8s.node.name", "value": {"stringValue": "worker-01"}},
    {"key": "service.instance.id", "value": {"stringValue": "worker-01"}}]},
  "scopeMetrics": [{"metrics": [
    {"name": "hw.energy", "unit": "J", "sum": {"aggregationTemporality": 2, "isMonotonic": true,
      "dataPoints": [{"attributes": [{"key": "hw.id", "value": {"stringValue": "cpu0"}},
                                     {"key": "hw.type", "value": {"stringValue": "cpu"}}],
                      "startTimeUnixNano": "1760000000000000000", "timeUnixNano": "1760000060000000000",
                      "asDouble": 15000}]}},
    {"name": "hw.power", "unit": "W", "gauge": {
      "dataPoints": [{"attributes": [{"key": "hw.id", "value": {"stringValue": "cpu0"}},
                                     {"key": "hw.type", "value": {"stringValue": "cpu"}}],
                      "timeUnixNano": "1760000060000000000", "asDouble": 250}]}}]}]}]}
```

## The Prometheus inputs

The controller manager reads two measured inputs from Prometheus: the power of each node (`NODE_POWER_SOURCE=prometheus`, the chart default; `cmd/controller-manager/nodepower.go`) and the facility readings (`ENABLE_FACILITY_METRICS=true`; `cmd/controller-manager/facility.go`). Producers write them as OpenTelemetry metrics pushed over OTLP to Prometheus' OTLP receiver: the simulator in emulate mode, an OpenTelemetry Collector, or any exporter that follows the contract. The controller manager does not receive OTLP; it runs PromQL instant queries, `GET <PROMETHEUS_ADDRESS>/api/v1/query`. Only the controller manager queries Prometheus; the scheduler extender reads `NodeTwin`. Package `pkg/controller/inputs` builds every query from a preset (`otel` by default; `kepler`, `kepler-legacy`, `legacy` and `custom` for other sources) under the receiver's name translation strategy.

Each input is one grouped query per reconcile (node power) or per poll (facility, every `FACILITY_POLL_INTERVAL`, first at start). The query aggregates by the key label, so the answer holds one series per node, cooling zone or rack, and every component of a node is in its sum; the answer is never read by keeping the first series returned. A key that comes back twice is refused (the result is counted as `error`), since it means two producers that Prometheus stores as one target. A node missing from the answer has no reading (`source: prometheus-no-data`), which is never the value of an earlier reconcile.

The facility poller logs PUE as `(IT power + cooling power) / IT power`. The twin uses the most local ambient temperature known to scale cooling stress ([Cooling and PUE](Cooling-and-PUE#cooling-stress-in-the-digital-twin)), and the IT or rack power for PSU stress ([Digital twin model](Digital-Twin-Model#psu-stress)).

### The contract

All names come from `pkg/otel/semconv`, and their Prometheus spellings from `pkg/otel/promname`, which is checked against the translator Prometheus uses (`tests/promql`). The `hw.*` names are OpenTelemetry semantic conventions v1.44.0 (Development stability); the `joulie.*` names are Joulie's own. The table of names, units, instruments and attributes is on the website page; `tests/docs` (`TestInputMetricNamesDocumented`) keeps it equal to the code.

Resource attributes every producer sets:

- `k8s.node.name`: the node a resource describes. It is the node identity of every node metric, and Prometheus keeps it on `target_info` and, when promoted, on every series.
- `service.instance.id`: unique per producer and node. Prometheus derives the `instance` label from it, so two producers that share one are stored as one target.
- `service.name`: the `job` label.

Producer rules, which the simulator follows and tests:

- One `cpu` component per CPU package (`hw.id` `cpu<socket>`) and one `gpu` component per GPU (`gpu<index>`). RAPL core, uncore and psys zones are never `cpu`; DRAM is `memory` (`hw.parent=cpu<socket>`) and is not part of node power.
- Whole-host energy only as `hw.host.energy` and `hw.host.power`, never as `hw.energy`; `hw.host.*` carries no `hw.type`.
- Counters never decrease, also across a producer restart (the simulator keeps them in a ledger it rewrites whole each tick). A counter that does go back is read as a reset: `rate()` counts it as a restart from zero and the HTTP reader drops that interval, so neither reads negative power, but `rate()` reads a spike.

The cooling zone and rack names are the values of the nodes' `joulie.io/cooling-zone` and `joulie.io/rack` labels.

### The queries

With the default window `[5m]` and the default naming, the `otel` presets run:

```promql
# node power, scope components, labels form
sum by (k8s_node_name) (max by (k8s_node_name, hw_type, hw_id) (rate(hw_energy_joules_total{hw_type=~"cpu|gpu"}[5m])) or on (k8s_node_name, hw_type, hw_id) max by (k8s_node_name, hw_type, hw_id) (hw_power_watts{hw_type=~"cpu|gpu"}))

# node power, target_info form: every inner selector X becomes
X * on (job, instance) group_left (k8s_node_name) max by (job, instance, k8s_node_name) (target_info and on (job, instance) X)

# node power, scope host
max by (k8s_node_name) (rate(hw_host_energy_joules_total[5m])) or on (k8s_node_name) max by (k8s_node_name) (hw_host_power_watts)

# facility
avg(joulie_facility_ambient_temperature_celsius)
sum(rate(joulie_facility_it_energy_joules_total[5m])) or sum(joulie_facility_it_power_watts)
sum(rate(joulie_facility_cooling_energy_joules_total[5m])) or sum(joulie_facility_cooling_power_watts)
avg by (joulie_cooling_zone_name) (joulie_cooling_zone_ambient_temperature_celsius)
sum by (joulie_rack_name) (rate(joulie_rack_energy_joules_total[5m])) or on (joulie_rack_name) sum by (joulie_rack_name) (joulie_rack_power_watts)
max by (k8s_node_name) (hw_host_ambient_temperature_celsius{k8s_node_name!=""} or hw_host_ambient_temperature_celsius{k8s_node_name=""} * on (job, instance) group_left (k8s_node_name) max by (job, instance, k8s_node_name) (target_info and on (job, instance) hw_host_ambient_temperature_celsius{k8s_node_name=""}))
```

- **Energy first.** The rate of the energy counter is read, and the power gauge only for a component that has no counter.
- **`max by (node, hw_type, hw_id)`** counts a component reported by two producers once. `hw_type` is part of the key: without it a `cpu` and a `gpu` component that share an `hw.id` collapse into one, and a node of 350 W reads 100 W.
- **`PROMETHEUS_RESOURCE_ATTRIBUTES`** picks the form: `labels`, `target_info`, or `auto`, which runs the labels form and falls back to the `target_info` form when the labels form returns nothing or a series lacks `k8s_node_name`. The node inlet query reads both forms at once.

The compatibility presets read exporters that do not speak OTLP:

```promql
# NODE_POWER_PRESET=kepler (Kepler 0.10 and later), scope components
sum by (node_name) (label_replace(rate(kepler_node_cpu_active_joules_total{zone=~"package(-[0-9]+-die-[0-9]+)?"}[5m]), "joulie_component", "cpu_active", "", "") or label_replace(rate(kepler_node_cpu_idle_joules_total{zone=~"package(-[0-9]+-die-[0-9]+)?"}[5m]), "joulie_component", "cpu_idle", "", "") or label_replace(rate(kepler_node_gpu_joules_total[5m]), "joulie_component", "gpu", "", ""))
# NODE_POWER_PRESET=kepler-legacy (Kepler 0.7 to 0.9), scope components and scope host
sum by (exported_instance) (label_replace(rate(kepler_node_package_joules_total[5m]), "joulie_component", "cpu", "", "") or label_replace(rate(kepler_node_gpu_joules_total[5m]), "joulie_component", "gpu", "", ""))
sum by (exported_instance) (rate(kepler_node_platform_joules_total[5m]))
```

- **Active and idle, not the CPU counter.** Kepler 0.12's `kepler_node_cpu_joules_total` is the RAPL counter as the kernel shows it, which wraps at `max_energy_range_uj`. Prometheus reads a wrap as a reset, so `rate()` over a window that holds one reads low. The active and idle counters accumulate Kepler's own increments across the wrap, never wrap, and add up to the zone's energy.
- **Package and die zones.** Kepler names a zone after its RAPL name file with the socket index stripped: `package-0` and `package-1` are one zone `package`, summed over the sockets. The zones of a multi-die package are named `package-N-die-M` and stay zones of their own. The `zone` matcher reads both.
- **`label_replace`** gives each branch its own label set: `a or b` drops every series of `b` whose labels equal one in `a`, which on a GPU node drops the GPU (100 W read instead of 300 W) and drops a zone's idle series behind its active one. A custom query that combines series with `or` needs the same guard.
- **Per-container counters.** Kepler also exports `kepler_container_*_joules_total`, which no preset reads; the controller manager reads node counters only.
- **`kepler-legacy` under a cap.** Kepler 0.7 to 0.9 split each counter into the modes `idle` and `dynamic`: the power of the lowest-load interval seen so far is the idle power of every later interval, and dynamic is the rest, or 0 when an interval measured less, while the idle energy is still reported in full. The preset sums both modes, so when a cap holds a package below the idle power Kepler recorded, it reads that recorded idle power, more than the package draws.

Under the UTF-8 name translation strategies the queries quote names: `{"hw.energy_joules_total", "hw.type"=~"cpu|gpu"}`. A unit that is not exactly `J`, `W`, `Cel`, `Hz` or `1` changes the suffix: a producer that writes unit `joule` gets `hw_energy_joule_total`, which the presets do not read. The full table is `pkg/otel/promname/testdata/prometheus-names.tsv`. `NoTranslation` is experimental in Prometheus; it works, but no default uses it.

### Pitfalls in detail

- **A series younger than its window reads low.** `rate()` extrapolates only a little before the first sample of a series: with 240 s of a 300 s window, a 350 W component read 298.6 W, and at `[5m]` a 400 W one read 180 W after 2 minutes. After a producer starts, wait one `PROMETHEUS_RATE_WINDOW` before trusting the reading.
- **A pushed counter reads low when its points arrive late.** Past the newest sample, `rate()` extrapolates by at most half the average interval between samples once that sample is older than 1.1 intervals. With pushed OTLP counters this happens whenever the lag (how old a point's `timeUnixNano` is when Prometheus stores it) exceeds a tenth of the export interval, and `rate()` then reads low by up to (lag + interval/2) / window. Keep the export interval well above the lag, or the rate window long: with a 60 s export (the OpenTelemetry default) and the default `5m` window, a lag below 6 s has no effect. An OpenTelemetry SDK's periodic reader stamps the time it collects, so its lag is the transport alone; the simulator does the same. A producer that stamps the time of an older reading adds that reading's age to the lag: with a 5 s export and a `30s` window, readings 0.6 to 0.9 s old made the facility IT power read 0.885 to 0.897 of the truth.
- **Nothing is promoted by default.** Prometheus copies no resource attribute onto the series unless `otlp.promote_resource_attributes` lists it, and the promotion list of the upstream OTLP guide leaves out `k8s.node.name` and `host.name`. Without promotion, `auto` reads through `target_info`.
- **`target_info` churn breaks a plain join.** When a producer restarts with new resource attributes, two `target_info` series share `job` and `instance` for a while, and `X * on (job, instance) group_left target_info` fails with HTTP 422 (many-to-many). Every join therefore goes through `max by (job, instance, k8s_node_name) (target_info)`. Two producers that share a `service.instance.id` are one target and still fail: give each its own.
- **The strategy must match.** A `PROMETHEUS_NAME_TRANSLATION` that differs from the receiver's `otlp.translation_strategy` selects no series.
- **Kepler GPUs.** Kepler reports node GPU energy only from 0.12, and only with its experimental GPU feature on, which is off by default. Without it the `kepler` preset reads the CPU packages alone, and a GPU node looks to have more headroom than it has.
- **Counters are not watts.** A custom query over a `*_joules_total` counter needs `rate()`; a counter read directly makes `measuredNodePowerW` climb forever.

## Grid carbon intensity

The facility input also reads the carbon intensity of the grid that supplies the cluster, but no preset does: Joulie defines no metric for a producer to push, and reads only the query of `FACILITY_CARBON_INTENSITY_QUERY`, written for whatever the operator already exports (an exporter of WattTime or Electricity Maps, or their own). The query must return one value; a bare metric name is wrapped in `avg(...)`, so two replicas of an exporter count once, while two grid zones are averaged, which a label matcher avoids. Two settings say what the value is:

- `FACILITY_CARBON_INTENSITY_UNIT`, a mass of CO2 or CO2 equivalent over an energy (default `gCO2eq/kWh`). The reading is converted to gCO2eq/kWh: WattTime's `co2_moer` in `lbsCO2/MWh` times 0.45359237, `kgCO2eq/MWh` unchanged. An unknown unit stops the controller manager at start.
- `FACILITY_CARBON_INTENSITY_SIGNAL`, `marginal` or `average`, with no default. A marginal value (the generators that follow a change in demand) and an average one (the whole generation mix) differ by design, so each reading keeps its signal and is compared only with readings of the same signal.

A value that is negative or not finite is an error, since no grid emits less than nothing by either signal: that poll's reading is unknown, counted in `joulie_twin_input_queries_total{input="carbon_intensity",result="error"}`, and not exported. Zero is a reading.

The controller manager exports what it read as the OpenTelemetry metric `joulie.grid.carbon_intensity` (gauge, unit `g/(kW.h)`, grams per kilowatt-hour in UCUM, attribute `joulie.grid.carbon_intensity.signal`), which Prometheus scrapes as `joulie_grid_carbon_intensity_grams_per_kW_h{joulie_grid_carbon_intensity_signal}`, the default translation of that name. It is a cluster metric, not a `NodeTwin` field. Each reconcile hands the facility snapshot, carbon intensity included, to the policy before it plans (`policy.Facility`), from the same poll the twins read; no policy acts on it yet ([Policy algorithms](Policy-Algorithms#reconcile-flow)).

## Diagnostics

- At start the controller manager logs one line per input with the source, the address, the preset, the scope, the naming, the resource attribute mode, the window and the query: `input node_power: ...` and `input facility <input>: ...`, the carbon intensity line with its unit and signal.
- When a query reads nothing, or not every node, it logs a hint once per kind: promote `k8s.node.name` (or use `auto`), enable `--web.enable-otlp-receiver` and match `otlp.translation_strategy`, or give every producer its own `service.instance.id`.
- `joulie_twin_input_queries_total{input,result}` counts every query by input and result (`success`, `partial`, `no_data`, `error`), and `joulie_twin_facility_*` and `joulie_grid_carbon_intensity_grams_per_kW_h` hold the facility readings. A facility gauge is absent while its input is unknown, so a stale reading never outlives the poll that lost it.
- `NodeTwin.status.powerMeasurement.source` is `prometheus` for a node read, `prometheus-no-data` otherwise.

## Host interfaces and the CRDs

In host mode the agent uses Linux interfaces: the RAPL energy and power cap files, and the cpufreq files for observed and enforced frequency bounds. The GPU host backends are `nvidia-smi` for NVIDIA power limits, and the hwmon files of the amdgpu and i915 or xe drivers for AMD and Intel, each write read back ([Agent control](Agent-Control#gpu-cap)). If a GPU backend is unavailable on a node, the result is `blocked`, not a silent success. The deployment mounts the host `/sys` into the container at `/host-sys`.

At runtime the agent publishes `NodeHardware`, the controller manager writes the `NodeTwin.spec` targets, the agent reads them, selects its backends from its environment, and writes control status under `NodeTwin.status.controlStatus`, which is the stable status contract. Other diagnostic snapshots present in some environments are auxiliary, not part of the API contract.
