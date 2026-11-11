# Configuration notes

The website's [Configuration Reference](https://joulie-k8s.github.io/Joulie/main/docs/getting-started/05-configuration-reference/) lists every environment variable, Helm value and flag with what it does, its accepted values and the effect of a bad value. This page holds the mechanism and the rationale behind them: how a setting is read, why its default is what it is, and what fails when it is wrong. Each section is named after the reference section it explains. The [Agent Runtime Modes](https://joulie-k8s.github.io/Joulie/main/docs/getting-started/daemonset/) and [Alerts and Runbooks](https://joulie-k8s.github.io/Joulie/main/docs/getting-started/07-runbooks/) pages have their sections at the end. Some mechanisms are also described with the component they belong to: the governor baseline and restore on [Agent control](Agent-Control), `powerDomains` and `defaultWatts` on [GPU sharing and backends](GPU-Sharing-and-Backends), `AgentReporting` on [Digital twin model](Digital-Twin-Model), `target_info` on [Telemetry inputs](Telemetry-Inputs), cumulative points and export timestamps on [Simulator telemetry](Simulator-Telemetry), and the pod completion Stage on [Scenario runs](Scenario-Runs) and [Simulator time and work](Simulator-Time-and-Work).

## Images

The chart values `agent.image.tag`, `controllerManager.image.tag` and `schedulerExtender.image.tag` (and `image.tag` in the simulator chart) default to empty, which pulls the chart's `appVersion`. A chart installed from `oci://registry.cern.ch/joulie` carries the version it was released with, so it runs the images of that release. A chart installed from a checkout has `appVersion: latest` and runs the newest stable release. A tag is set only to run other images, for example an own build.

Pre-releases (a GitHub pre-release, or a version such as `0.2.0-rc0`) are published under their version only and never move `latest`.

Every image (`joulie-agent`, `joulie-controller-manager`, `joulie-scheduler`, `joulie-simulator`) is a multi-arch index of `linux/amd64` and `linux/arm64`, so each node pulls the image of its own architecture. The kubectl plugin is released for `linux` and `darwin`, each on `amd64` and `arm64`.

## Agent

`SPEC_READ_TIMEOUT` (default `5m`) bounds how long the agent tolerates failed reads of its `NodeTwin` spec. While reads fail within it, the agent leaves the node as it is. Past it the agent relaxes every cap and puts the governor baseline back, as it does when the spec is gone, and keeps the node that way until a read succeeds.

## Agent governor control

The agent always discovers the CPU and GPU governors of its node and publishes them in `NodeHardware`. It writes the presets of its `NodeTwin` (`spec.cpu.governor`, `spec.gpu.governor`) only with `GOVERNOR_WRITES` true, and the controller manager writes those fields only with its own `GOVERNOR_CONTROL` on.

- **Baseline.** The settings the agent puts back live in `NodeHardware`. The baseline follows every discovery until the agent's first governor write, so a change an operator makes before writes are on is what a restore puts back. From that write it stays fixed until a restore. The agent puts it back when a field disappears from the spec.
- **Writes off.** With `GOVERNOR_WRITES` false the agent reports `disabled` for a preset and writes no preset, but still puts back, once, the settings it changed in an earlier run (result `restored`).
- **Restore on exit.** With `GOVERNOR_RESTORE_ON_EXIT` true, SIGTERM or SIGINT puts the baseline back before the agent exits, for every component it changed. A rolling update of the agent therefore restores the baseline, and the new agent applies the preset again. SIGKILL and OOM kills restore nothing.
- **Privileges.** Writes use the agent's existing `/host-sys` mount, root user and privileges, the ones the DVFS fallback uses, so the pod spec does not change. Without them the result is `refused` and `NodeHardware` shows `writable: false`.
- **NVIDIA.** NVIDIA presets run `nvidia-smi -i <pci bus id> -lgc` or `-lmc`, so they need `nvidia-smi` in the agent; without it the result is `error`, as for caps. The native setting of each preset is on [Governors](Governors).
- **No writes.** In the HTTP control mode (`TELEMETRY_CPU_CONTROL` or `TELEMETRY_GPU_CONTROL` `http`) and in pool mode the agent writes no governor and reports `unsupported`.

## Agent telemetry and control backends

**HTTP CPU telemetry.** Each answer of `TELEMETRY_CPU_HTTP_ENDPOINT` is one OTLP JSON `ExportMetricsServiceRequest`. The agent sums the `hw.type=cpu` components, from the rate of `hw.energy` or else the `hw.power` gauge, of the resource whose `k8s.node.name` is the node; a resource without that attribute is read too. The legacy `packagePowerWatts` JSON is still read, with one warning per endpoint and node, until v0.4.0: its power is the first positive of `packagePowerWatts` and `cpu.packagePowerWatts`, and there is no reading when neither is positive. An answer over 8 MiB is an error.

**HTTP CPU control mode.** With `TELEMETRY_CPU_CONTROL=http`, any `TELEMETRY_CPU_CONTROL_MODE` but `dvfs` sends a cap in watts as `rapl.set_power_cap_watts`. A percent cap on a node without RAPL files is first resolved against the hardware catalog's package cap range of the node's CPU, times its socket count. `dvfs` sends `dvfs.set_throttle_pct` for a percent cap and runs the DVFS loop for a cap in watts. The website's [CPU enforcement algorithm](https://joulie-k8s.github.io/Joulie/main/docs/architecture/agent/#cpu-enforcement-algorithm) describes both.

## Agent chart values

The DaemonSet and the emulated agents share one pod spec, `joulie.agentPodSpec` in `charts/joulie/templates/_helpers.tpl`, so `agent.tolerations`, `agent.runtimeClassName` and the `agent.extra*` hooks apply to both; the pool StatefulSet takes none of them. Emulated agents ignore `agent.hostNetwork` and `agent.privileged`.

- **`agent.tolerations`.** The default, `- operator: Exists`, tolerates every taint, so the agent runs on every node `agent.daemonset.nodeSelector` picks, GPU nodes with their vendor's taint and dedicated pools included: the node selector, not the taints, decides where it runs. A list replaces the default, and `[]` tolerates none. A managed node the agent does not reach is still planned, its caps are never enforced, and its `NodeTwin` says so (Managed nodes without an agent, below).
- **`agent.emulated.root`.** The simulator's `SIM_HWEMU_ROOT`. Each emulated agent mounts its node's tree from there: `sys` at `/host-sys`, `cpuinfo` over `/proc/cpuinfo` (read-only), `state` at `/emu/state`, `bin` at `/emu/bin` (read-only), `<root>/lib` at `/emu/lib` (read-only), and `dev/nvidiactl` at `/dev/nvidiactl` for an entry with `devNvidiactl`.
- **`agent.emulated.fuse`.** Mounts `sys` and `state` from the simulator's FUSE views, `<root>/fuse/<name>/sys` and `<root>/fuse/<name>/state`, with mount propagation `HostToContainer`; the other mounts stay on the tree. The DaemonSet ignores it.
- **`agent.emulated.nodes`.** Entry `i` becomes the Deployment `joulie-agent-emu-<i>`, with strategy `Recreate`, no host network and no privileges. The simulated cluster writes one entry per node the DaemonSet would reach, judged from the DaemonSet's own render.

## Agent GPU tools

**NVIDIA.** The agent reads and caps NVIDIA GPUs by running `nvidia-smi` from its `PATH`. The agent image (`gcr.io/distroless/static`) ships no GPU tool, and has no C library and no ELF loader, so mounting the host's `nvidia-smi` alone is not enough: it is dynamically linked (`file $(command -v nvidia-smi)` on a GPU node shows it) and also needs the loader and the NVML library (`libnvidia-ml.so.1`). `agent.runtimeClassName` (a container runtime that injects the driver's tools and libraries, such as the NVIDIA one) or `agent.extraVolumes` and `agent.extraVolumeMounts` with `agent.extraEnv` (a host directory) bring them in. No combination has been verified on a real NVIDIA node yet.

The NVIDIA inventory is `nvidia-smi --query-gpu=index,power.min_limit,power.max_limit,power.limit,power.draw,name,power.default_limit --format=csv,noheader,nounits`; a wrapper that answers for `nvidia-smi` must answer that query.

**AMD.** AMD GPUs need no tool: the agent reads and writes the `power1_cap` files of their amdgpu hwmon devices under `/host-sys`, which needs a root agent and a writable `/host-sys`, as the chart gives by default. It runs `rocm-smi --showproductname` only as a vendor probe, and never runs `amd-smi`. The file ranges are on [GPU power model](GPU-Power-Model).

**Intel.** Intel GPUs need no tool either: the agent reads and writes the `power1_max` or `power2_max` files of their i915 or xe hwmon devices under `/host-sys`, with the same root agent and writable `/host-sys`, and reports the GPU control backend `host-intel`.

**`NodeHardware` fields.** `gpu.capRangePerGpu.defaultWatts` is the NVIDIA `power.default_limit`, and `maxWatts` when it prints none within the range; on AMD it is always `maxWatts`, because the driver rewrites `power1_cap_default` with the cap in force. `gpu.powerDomains` is the number of GPUs that hold a power limit of their own, published only when it is below `gpu.count`, as on two-die AMD packages such as the MI250X; the controller manager and the scheduler extender multiply the per-GPU maximum by it, and by the count when it is absent.

**Failure messages.** A tool that cannot run shows as `error` with a message starting `gpu inventory failed`, or as `blocked` with `no supported GPU backend detected` when the vendor cannot be told either; the GPUs then keep their limits.

| Node | Message |
|------|---------|
| AMD without the amdgpu driver | `gpu inventory failed: no amdgpu hwmon device under bus/pci/devices` |
| AMD, a cap the driver refuses or a read-only `/host-sys` | `error` naming the GPU's bus id |
| Intel labelled as one, without an i915 or xe hwmon device | `gpu inventory failed: no i915 or xe hwmon device with a power limit under bus/pci/devices` |
| Intel whose driver shows no `power<N>_rated_max` | `blocked` with `the power limit range of the Intel GPUs is unknown` |
| Intel, a limit the hardware clamps | `error` with the value it reads back |

The simulated cluster reproduces both sides: `fakesmi` fails as the real tool does when something it needs is missing (Simulator hardware emulation, below), and the harness either mounts those files (`toolDelivery: mounted`) or not (`toolDelivery: none`).

## Managed nodes without an agent

The controller manager plans every managed node, whether or not an agent runs there, and writes the condition `AgentReporting` into the node's `NodeTwin` `status.conditions`: `True` (reason `NodeHardwareCurrent`) while an agent publishes the node's `NodeHardware`, `False` when no agent has published it (`NoNodeHardware`) or its last write is more than 15 minutes old (`NodeHardwareStale`). With `False` the caps in `spec` are planned and not enforced. The controller manager logs a warning each time a node turns `False`, and counts the managed nodes per status and reason in the gauge `joulie_twin_nodes_agent_reporting`.

## Measured node power

**Query.** With `NODE_POWER_SOURCE=prometheus` the controller manager runs one grouped PromQL query per reconcile (`GET <address>/api/v1/query`) and reads every node from the answer; with `http` it reads one OTLP JSON document per node. The `otel` preset reads the OpenTelemetry hardware metrics that producers push to Prometheus' OTLP receiver.

**`PROMETHEUS_NAME_TRANSLATION`.** It spells the metric and label names of the `otel` presets, and, under every facility preset, the key labels of the zone, rack and node inputs, which Prometheus translates the same way.

**`PROMETHEUS_RESOURCE_ATTRIBUTES=auto`.** The `labels` form is tried first, then the `target_info` form when the first returns nothing or a series lacks the node label. The controller manager keeps the form that works until that form returns nothing or fails, and logs every switch. `target_info` joins on `job` and `instance` and needs no promotion of `k8s.node.name`.

**Kepler presets.** `kepler` (Kepler 0.10 and later) reads the active and idle energy counters of the CPU package and die zones, which never wrap, plus the GPU energy counter. `kepler-legacy` (Kepler 0.7 to 0.9) reads package and GPU energy. A preset other than `custom` together with `NODE_POWER_PROMETHEUS_QUERY` stops the controller manager at start, so a query is never silently ignored.

**Custom queries.** A `NODE_POWER_PROMETHEUS_QUERY` with `{node}` runs once per node with the node name filled in, and every series it returns is summed; a warning names a node whose query returns more than one. The query must return instantaneous power in watts. Energy exporters publish cumulative joules counters, which grow without bound, so they have to be converted with `rate()`, as the presets do:

```promql
rate(kepler_node_platform_joules_total{exported_instance="{node}"}[5m])
```

`NODE_POWER_PRESET=kepler-legacy` with `NODE_POWER_SCOPE=host` reads the same series without a custom query. Passing a counter directly makes `measuredNodePowerW` climb forever, which drives power headroom negative and cooling stress to 100 % on every node. The controller manager logs a warning when a reading exceeds twice the node's TDP.

**HTTP source.** `NODE_POWER_HTTP_ENDPOINT` is read with the rules of the `otel` preset under `NODE_POWER_SCOPE`. The legacy `packagePowerWatts` JSON is still read with a warning until v0.4.0: its power is the first positive of `packagePowerWatts` and `cpu.packagePowerWatts`, whatever `NODE_POWER_SCOPE` says, and 0 W when neither is positive. An answer over 8 MiB is an error (`source: http-error`).

## Power cap configuration

**CPU of GPU nodes.** A GPU node never gets `ECO_CAP_WATTS`, and its CPU gets `PERFORMANCE_CAP_WATTS` whatever the node's profile: capping the CPU of a GPU node slows the GPU data feed by more than it saves. `CPU_ECO_CAP_ON_UNCAPPABLE_GPU_NODES` covers GPU nodes whose `NodeHardware` reports GPUs without control (`status.gpu.controlAvailable` false), such as Intel GPUs without a default limit in sysfs and NVIDIA boards whose power limits read `[N/A]`; other GPU nodes get no eco CPU cap whatever it says.

**What a GPU node is.** The GPU caps apply to every GPU node, per physical GPU: a node whose agent lists GPUs, whose labels state a GPU count (`joulie.io/hw.gpu-count`, `nvidia.com/gpu.count` except when the single MIG strategy exposes MIG devices, product suffixed `-MIG-`, or Intel's `gpu.intel.com/device.count`), or that advertises whole GPUs, MIG devices, AMD partitions or shared replicas.

**`GPU_PRODUCT_LABEL_KEYS`.** The default list is read in order, first match wins. The AMD node labeller names the board in `amd.com/gpu.product-name` (and `beta.amd.com/gpu.product-name`); `amd.com/gpu.product` is the older key. Intel's NFD rules name a data center GPU in `gpu.intel.com/product` (for example `Flex_170`). The AMD family code in `amd.com/gpu.family` (for example `GC_11_0_0`) names no board, so it comes last. When its GPU inventory fails, or names no model, the agent reads these default labels, in this order; it does not read the variable. A product read through these keys loses the suffixes GPU feature discovery appends (`-MIG-<profile>`, `-MIG-INVALID`, `-SHARED`).

## Governor control

**`CPU_GOVERNOR_ECO_PRESET`.** The default `efficiency` is provisional. In the simulator's governor exploration (website, Governor exploration, "Acceptance: Tier A half") it passes the experiment's Tier A half (lower energy, eco p95 slowdown within 20 %) on 2 of the 5 CPU drivers and its sensitivity check on 1, so as a default for every driver it does not pass, and it lengthens compute-bound bursts.

**`GPU_GOVERNOR_ECO_CEILING_PCT_OF_MAX`.** The default 80 is provisional. In the same exploration a ceiling of 75 slowed eco work past the eco class's 20 % p95 limit on every GPU model that can express it, and 80 did not on any. [Governors](Governors) says what that saving rests on.

**`GPU_GOVERNOR_MODEL_PRESETS_JSON`.** Keys are matched against the GPU product label value, like `GPU_MODEL_CAPS_JSON`, and also against the GPU model the agent reports. A field left out keeps the default, `""` writes none for that model, and an invalid field is dropped with a warning.

**GPU presets.** What each preset does, why no default selects `sustained` (a model is opted in through `GPU_GOVERNOR_MODEL_PRESETS_JSON` once a measurement on that model shows the gain), and the native settings per family are on [Governors](Governors). `peak` turns idle gating off on AMD GPUs; `efficient` puts the compute clock under the ceiling and leaves the data path dynamic.

## Facility metrics

The twin uses the IT power for PSU stress and the ambient temperature for cooling stress, and the controller manager logs PUE as `(IT power + cooling power) / IT power`. An input whose query fails or returns nothing is unknown until a later poll reads it, never the value of an earlier poll. The policy and the twins of a reconcile read the same poll.

A query variable replaces its input's query under any preset. A bare metric name is aggregated by the input's key label, `avg` for a temperature and the carbon intensity and `sum` for a power, so `FACILITY_IT_POWER_QUERY=ups_output_power_watts` runs `sum(ups_output_power_watts)`. Any other query is kept as written and must return one series, or for the zone, rack and node inputs one series per key carrying the key label.

## Grid carbon intensity

Joulie ships no carbon intensity provider; an operator who already exports one to Prometheus (an exporter of WattTime or Electricity Maps, or one of their own) points `FACILITY_CARBON_INTENSITY_QUERY` at it.

- **One series.** A bare metric name that holds several grid zones is averaged across them, so the query selects the cluster's zone with a label matcher.
- **Units.** The reading is converted to gCO2eq/kWh: 1000 lbs CO2/MWh is 453.59 gCO2eq/kWh, and kgCO2eq/MWh equals gCO2eq/kWh. The mass basis, CO2 or CO2 equivalent, stays the provider's. `lbsCO2/MWh` is the unit of WattTime's `co2_moer`.
- **Signal.** The reading keeps its signal (`marginal`, such as WattTime's MOER, or `average`, such as Electricity Maps), so a marginal value is never compared with an average one.
- **Errors.** A negative or non-finite value, which no grid has, is an error: that poll's reading is unknown and counted under `result="error"`.
- **Use.** It is a cluster reading, handed to the policy with the rest of the facility snapshot. It is not a `NodeTwin` field, and no policy acts on it yet.

## Scheduler extender

**Host network.** With `schedulerExtender.hostNetwork: true` the chart deploys the extender with strategy `Recreate`: an old and a new pod cannot hold the host port on one node, so a rolling update would never finish. Pods are still scheduled while the extender restarts only if the scheduler configuration marks it `ignorable: true`; otherwise `schedulerExtender.nodeName` keeps the new extender pod from waiting for the scheduler that waits for it.

**Scraping.** The Service's `prometheus.io/*` annotations match the ones the agent's and the controller manager's metrics Services carry. With the Prometheus Operator a ServiceMonitor selects the Service's `metrics` port instead; tutorial `examples/03-grafana-dashboard` has one for each component.

## Simulator thermal model

Temperature follows a first-order lag toward ambient plus power over the watts per degree, and is reported in the telemetry. In a node class, a class with only a start threshold makes the simulator ignore every class, with one warning in the log, and a class with only a full threshold throttles from 0 °C. [CPU power model](CPU-Power-Model) and [GPU power model](GPU-Power-Model) describe the throttling.

## Simulator hardware emulation

**Tool requirements.** A tool that `tools.json` lists first checks the requirements of its entry, in order, under `HWEMU_ROOTFS`: each requirement is a list of paths, and one existing path meets it. The first requirement with none of its paths present ends the call, before any GPU state is read, with the exit code and message the real tool gives without that file. The requirements are profile data (`gpus.tools[].requires`); a tool without requirements always runs. Every builtin GPU profile lists, the NVIDIA ones for `nvidia-smi` and the AMD ones for `rocm-smi` and `amd-smi`:

| Tool | Requirement (any one path) | Exit | Message |
|------|----------------------------|------|---------|
| `nvidia-smi` | `/lib64/ld-linux-x86-64.so.2`, the ELF loader | `127` | none: exec fails, which a shell reports as 127 |
| `nvidia-smi` | in this order, `libpthread.so.0`, `libm.so.6`, `libdl.so.2`, `librt.so.1` and `libc.so.6`, each under `/lib/x86_64-linux-gnu`, `/usr/lib/x86_64-linux-gnu`, `/lib64` or `/usr/lib64` | `127` | the loader's `nvidia-smi: error while loading shared libraries: <library>: cannot open shared object file: No such file or directory` for the first one missing |
| `nvidia-smi` | `/usr/lib/x86_64-linux-gnu/libnvidia-ml.so.1` or `/usr/lib64/libnvidia-ml.so.1` | `12` | `NVIDIA-SMI couldn't find libnvidia-ml.so library in your system. ...`; 12 is nvidia-smi's "NVML Shared Library couldn't be found or loaded" |
| `rocm-smi`, `amd-smi` | `/usr/bin/env`, from the scripts' `#!/usr/bin/env python3` | `127` | none |
| `rocm-smi`, `amd-smi` | `/usr/bin/python3` or `/usr/local/bin/python3` | `127` | `/usr/bin/env: 'python3': No such file or directory` |

In the simulated cluster, `toolDelivery: mounted` mounts one stub file at the first path of each requirement: seven on an NVIDIA node (the loader, the five libraries and NVML), two on an AMD node. An empty `HWEMU_ROOTFS` is the default, `/`. Only a caller of package `simulator/pkg/hwemu/smi` that builds its own `Env` with an empty `RootFS` skips the checks, as the in-process agent tests do.

**`HWEMU_STATE_ROOT`.** The `state/` directory holds `tools.json`, which lists the tools the node has and the variant each one emulates, the NVML state of NVIDIA GPUs, and the per-card AMD values sysfs has no text attribute for (`amdgpu/card<N>/`).

**`HWEMU_UNPRIVILEGED`.** With it true, a set changes nothing: `nvidia-smi -pl`, `-pm`, `-lgc`, `-lmc`, `-rgc` and `-rmc` exit 4 with `Insufficient Permissions`; `amd-smi set` and `reset` fail with `PermissionError: Command requires elevation`; a `rocm-smi` set exits 0 with the failure only at `--loglevel debug`, and prints nothing at all on a family whose profile sets `gpus.dpm.unprivilegedSetIsNoop`. Reads work as with root.

## Simulator emulate mode

- **Scope.** Nodes the spec does not list keep the label-based model, and `/control/<node>` answers 409 for an emulated node, whose limits are written to its files instead.
- **`SIM_HWEMU_ROOT`.** Holds one `<node>/` per spec node, `lib/fakesmi` and `facility-ledger.json`, and `fuse/` with `SIM_HWEMU_FUSE`. One simulator holds it at a time; a second one fails to start.
- **`SIM_HWEMU_FUSE`.** With FUSE, a write the kernel would refuse fails at once with its errno, a write it takes is in effect at once, and energy counters move at read time. It needs `/dev/fuse`, and as root `CAP_SYS_ADMIN`; another user needs `fusermount3`.
- **`SIM_EMULATE_TICK`.** A tick that runs late is counted and the next one catches up.
- **`SIM_GPU_RECEIVER_GATE=on`.** Enables the gate on every GPU profile with the profile's fractions; a profile that leaves a fraction unset lets the whole link through. A gated copy slows the v1 job that makes it. The gate is described on [GPU power model](GPU-Power-Model), Peer transfers.
- **`SIM_EMULATE_WORKERS`.** A step is mostly system calls on the node's files, which contend past about 12 workers, hence the default cap of 12; a set value is used as given.
- **`SIM_FAKESMI_SOURCE`.** The installed copy is replaced by rename, and only when its sha256 changed.
- **`emulate.enabled`.** Also runs the pod as root with strategy `Recreate`, adds a readiness probe on `/readyz` (ready once every tree exists), and leaves out `SIM_WORKLOAD_TRACE_PATH`, so a run starts through the run API or from a trace set in `extraEnv`.
- **`emulate.fuse`.** Runs the pod privileged with `CAP_SYS_ADMIN`, the hostPath `/dev/fuse` (type `CharDevice`) and mount propagation `Bidirectional` on `emulate.root`, which must be on a shared mount of the host.
- **`emulate.clusterSpec`.** The chart stores the spec in the ConfigMap `joulie-simulator-cluster-spec`, mounts it at `/etc/joulie-sim-spec` and points `SIM_CLUSTER_SPEC` at it; a changed spec restarts the pod.

## Simulator workloads and scenarios

**Validation.** A trace line may be up to 16 MiB. The legacy engine names pods `sim-<jobId>`, sanitized and at most 50 characters; a name already taken gets the lowest free `-<n>` suffix. `SIM_BASE_SPEED_PER_CORE` that does not parse as a number is ignored without a warning.

**Run API.** In v1 emulate mode the simulator serves one run at a time on its HTTP port; in every other mode the paths answer 412.

- `POST /sim/v1/runs` takes `runId`, an optional `trace` (a path inside `SIM_RUNS_DIR`, default `<SIM_RUNS_DIR>/<runId>/trace.jsonl`; any other path is refused, since the API has no authentication), an optional `clusterName`, and `options` that override the workload settings for this run (`owner`, `intent`, `completion`, `namespace`, `jobTTL`, `nodeSelector`, `tolerations`, `maxCreatesPerTick`, `stallReport`, `baseSpeedPerCore`; an empty `nodeSelector` or `tolerations` clears the default, `null` keeps it). It answers 201 with `runId`, `jobs`, `groups` and `startedAt`; 400 for a bad request or trace, naming the trace line; 409 while a run is active, or when the run id already has results.
- `GET /sim/v1/runs/current` answers 200 with the active or last run's status: `phase` (`running`, `finished` or `aborted`), `elapsedSeconds`, `allSubmitted`, the jobs per state and `runStalled`; 404 before the first run.
- `POST /sim/v1/runs/current/finish` ends the run; jobs not done end incomplete. `?cleanup=true` also deletes the run's Job objects, with their pods, or its bare pods, in the background: one `deletecollection` call per namespace by the run's label, or one delete per object when the role lacks that verb. It answers 200 with the final status once the run's files are closed.

**Permissions.** The `joulie-simulator` ClusterRole of `charts/joulie-simulator` grants `get`, `list`, `watch`, `create` and `delete` on pods and nodes, which both engines use. With `rbac.workloadRuns` (by default when `emulate.enabled` is true) it adds what a v1 run needs: `patch` and `deletecollection` on pods, for the completion annotation and the cleanup; `get`, `list`, `watch`, `create`, `delete` and `deletecollection` on `batch` jobs, for the Job objects and their cleanup; and `get`, `list` and `watch` on `joulie.io` nodetwins, which a run observes for each node's schedulable class and never writes.

**KWOK Stage.** With `SIM_WORKLOAD_COMPLETION=kwok`, a pod ends only through a KWOK Stage named `pod-complete` that selects Running pods annotated `sim.joulie.io/complete: "true"`: `scripts/simcluster/manifests/stage-pod-complete.yaml`, adapted from KWOK v0.8.0. It replaces KWOK's own `pod-complete` Stage, which completes every Running pod a Job owns on a timer, before it did its work. The simulated cluster applies it after KWOK's Stages; another KWOK cluster applies it the same way, or sets `SIM_WORKLOAD_COMPLETION=delete`. `simscenario run` refuses a cluster whose `pod-complete` Stage does not select the annotation.

**Stalls.** `SIM_WORKLOAD_STALL_REPORT` counts a job or run as stalled only when all of these hold for its duration: a submitted job not done, no progress, no pod becoming Running or Succeeded, and every Pending pod `Unschedulable`. Jobs not yet due never count.

## Simulator telemetry export

The export follows the OpenTelemetry exporter specification with three deviations:

- Only `http/json` is supported; the specification's default is `http/protobuf`, and any other protocol stops the start.
- Nothing is pushed without an endpoint; the specification's default is `http://localhost:4318`.
- A 404 from the logs endpoint turns the logs push off after one warning. Prometheus has no logs receiver, so a base endpoint pointing at Prometheus would otherwise fail on every push.

Points are cumulative: Prometheus rejects delta temporality unless its `otlp-deltatocumulative` feature is on. A push is retried on 429, 502, 503 and 504, honouring `Retry-After`, and never on 400 (such as out-of-order samples) or 500. Each request carries at most 64 node resources, plus the facility. `OTEL_RESOURCE_ATTRIBUTES` never overrides `service.instance.id`, `k8s.node.name` or `host.name`.

## Simulator hardware profiles

Local profiles (`SIM_PROFILES_DIR`) stay outside the repository and are the only ones whose measured sources (`measured:` provenance) may name the machine they were measured on, such as a calibration of one's own nodes. A builtin profile may cite a measurement too, but describes the machine by its hardware only.

A directory with no `*.yaml` in it, such as a mounted ConfigMap that holds no profile yet, means the builtin profiles only; hidden entries (a leading dot) are skipped. A directory that does not exist, a path that is not a directory, a `*.yml` file, or a `.yaml` suffix in another case such as `.YAML` are errors, never a fallback to the builtins.

A local profile may extend (`extends:`) a builtin profile or another local one, by the same merge rules the builtins use. It may not take a builtin's name, since one of the two would be hidden: it takes a new name and extends the builtin instead. The simulator logs the local profiles once, as `local profiles loaded dir=<dir> profiles=<names>`.

## Agent runtime modes

**Pool mode** preserves per-node semantics but shards the logical node controllers across replicas: each pod of the StatefulSet `joulie-agent-pool` runs the agents of the nodes it owns, `fnv32(nodeName) % POOL_SHARDS == POOL_SHARD_ID`, and controls them over the simulator's HTTP API. It runs the KWOK experiments with a real controller manager and scheduler and no physical hardware. `daemonset` mode is the one for real `/host-sys` enforcement.

**Emulated mode** renders one Deployment `joulie-agent-emu-<i>` per entry of `agent.emulated.nodes`, on the node that runs the simulator in emulate mode. Each runs the unmodified agent binary for one node, with that node's emulated tree mounted where the agent reads `/sys`, `/proc/cpuinfo` and the GPU tools, a literal `NODE_NAME`, and no host network or privileges.

**Scope.** Pool mode selects nodes with `POOL_NODE_SELECTOR` (chart default `joulie.io/managed=true`), DaemonSet mode with `agent.daemonset.nodeSelector` (chart default `joulie.io/managed: "true"`). Nodes without the label are outside the controller manager's policy scope, and no DaemonSet agent pod is scheduled on them. Every labelled node gets an agent pod whatever its taints, since `agent.tolerations` tolerates every taint, and whatever its architecture, `amd64` or `arm64`.

## Alerts

The website's [Alerts and Runbooks](https://joulie-k8s.github.io/Joulie/main/docs/getting-started/07-runbooks/) page gives each rule of `charts/joulie/alerts/joulie-alerts.yaml` with its runbook. This section says why each expression and `for:` duration is what it is.

**JoulieCapNotApplied** (`for: 15m`). The agent reconciles every 20 seconds (`RECONCILE_INTERVAL`), so a write that fails once and works on the next reconcile never fires; 15 minutes of the same result is about 45 reconciles, never a transient. The twin counts a GPU cap that does not apply as no cap.

**JoulieAgentWritesBlocked** (`for: 20m`, window `10m`). The agent skips a status write when nothing changed and rewrites an unchanged status every 5 minutes, so a blocked agent fails at least once every 5 minutes and the 10 minute window always holds a failure. A single refused write, such as a conflict during an API server restart, keeps the expression true for at most 10 minutes, under the 20 minute `for`. The alert fires 20 to 25 minutes after the writes start failing: the counter of a node's first failure starts at 1, which `increase` cannot tell from a counter that was always there, so the window holds a failure from the second one on, 5 minutes later. The runbook's 6 minute staleness check is the 5 minute rewrite plus a reconcile.

**JoulieTwinStale** (`> 300`, `for: 5m`). The controller manager reconciles every minute (`RECONCILE_INTERVAL`), so a healthy twin is at most a minute or two old. 300 seconds is the scheduler extender's default staleness threshold (`TWIN_STALENESS_THRESHOLD`), and the 5 minute `for` lets a slow reconcile or a restart pass. A node planned but never written counts from the reconcile that first planned it. A refused `NodeTwin` spec write ends the reconcile at that node. A slow Prometheus delays every reconcile, since each one queries the inputs.

**JoulieNodePowerNoData** (`for: 15m`). The default node power query takes a 5 minute `rate()` (`PROMETHEUS_RATE_WINDOW`), so a new node, or one whose exporter restarted, has no reading for up to one window plus a scrape or two; 15 minutes is three windows. `static` measures nothing by configuration and never fires. The `http` source reads OTLP JSON, so an endpoint that answers in another format reads as `http-error`.
