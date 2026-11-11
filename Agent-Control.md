# Agent control

What the node agent reads and writes on its node, and how: governor discovery and control, the CPU cap with its DVFS fallback, the GPU cap of each vendor, the performance to eco transition it enforces, and the cap results it reports. The website's [Joulie Agent](https://joulie-k8s.github.io/Joulie/main/docs/architecture/agent/) page is the summary for users, and the variables are in the [configuration reference](https://joulie-k8s.github.io/Joulie/main/docs/getting-started/05-configuration-reference/#agent). What each governor preset becomes on each driver and GPU family is on [Governors](Governors). Code references name the symbol first, then its file (see [Home](Home) for which code).

## Kubernetes client limits

The agent and the controller manager raise their Kubernetes API client rate limits to `KUBE_CLIENT_QPS=50` and `KUBE_CLIENT_BURST=100`. The default Go client limits (QPS 5, Burst 10) can let an agent pool process only a fraction of its managed nodes per reconcile cycle, so eco caps would not be applied on time in large clusters.

## Governor discovery

At every reconcile the agent reads the frequency governors of its node, without writing anything, and publishes them in `NodeHardware.status` (`discoverGovernors`, `cmd/agent/governor_discovery.go`; the readers are in `pkg/governor/discover`). Discovery is always on; whether the agent ever writes a governor is a separate switch.

| Component | Reads (under the host `/sys` mounted at `/host-sys`) | Publishes |
|---|---|---|
| CPU | every `devices/system/cpu/cpufreq/policyN/`: `scaling_driver`, `scaling_governor`, `scaling_available_governors`, `energy_performance_preference`, `energy_performance_available_preferences`; `cpufreq/boost`, `intel_pstate/{status,no_turbo}`, `amd_pstate/status`, each policy's `boost`; the `hwp` flag of `/proc/cpuinfo` | `cpu.governor`: `driver`, `driverMode`, `current` (`mixed` when the policies differ), `available`, `epp`, `boost` (`state`, `scope`), `presets`, `baseline`, `writable` |
| CPU landmarks | `cpuinfo_min_freq`, `cpuinfo_max_freq` and `base_frequency` of every policy | `cpu.landmarks`: `minFreqMHz` (lowest minimum), `maxBoostMHz` (highest maximum), `nominalFreqMHz` (highest base frequency, intel_pstate only) |
| AMD GPU | every `bus/pci/devices/<bus id>/` with vendor `0x1002` and a `power_dpm_force_performance_level` file (and a `driver` link naming `amdgpu` where there is one): the level, the lowest and highest levels of `pp_dpm_sclk`, `pp_dpm_mclk`, `pp_dpm_fclk`, whether `pp_od_clk_voltage` exists | `gpu.governor` with `mechanism: amdgpu-sysfs`, `current` (the level, `mixed` when the GPUs differ), `uniform`, `presets`, `clockRangesMHz` (`graphics`, `memory`, `fabric`), `baseline` per bus id, `writable` |
| NVIDIA GPU | only when the `nvidia-smi` inventory query answers, as for caps: `nvidia-smi --query-gpu=pci.bus_id,clocks.sm,clocks.mem,clocks.max.sm,clocks.max.mem,pstate,clocks_throttle_reasons.active --format=csv,noheader,nounits`, asked again with `clocks_event_reasons.active` when a driver rejects that field, and `nvidia-smi -q -d SUPPORTED_CLOCKS` | `gpu.governor` with `mechanism: nvidia-smi`, `current: unknown`, `presets`, `clockRangesMHz` (`graphics`, `memory`), `baseline` per bus id |

Rules:

- GPUs are keyed by PCI bus id, never by a tool's index: `rocm-smi` and HIP enumerate GPUs in opposite orders.
- `presets` lists every preset the node accepts with the result it gives, `applied` or `equivalent`, and the native setting it maps to (`pkg/governor` is the only place that mapping lives). A preset the hardware cannot express is left out; on a node with several GPUs a preset is listed only when every GPU accepts it. The efficient GPU preset is judged at the default ceiling of 80 % of the maximum compute clock.
- The NVIDIA architecture comes from the GPU feature discovery labels `nvidia.com/gpu.compute.major` and `minor`, then the product name, then `nvidia.com/gpu.family`. A GPU older than Ampere has no mapping, so nothing is queried and no block is published.
- A clock lock cannot be read back on NVIDIA, so the baseline level is `unknown`, `current` is `unknown` until the agent sets a lock of its own (then it is the agent's record, such as `-lgc 300,1100`), and `uniform` is false. When either `nvidia-smi` query fails, `gpu.warnings` names the query that failed; the cap path is unaffected.
- The static NVIDIA facts (bus ids, supported and maximum clocks) are kept between reconciles (`nvidiaFactsCache`, `cmd/agent/governor_discovery.go`) and queried again after a failed `nvidia-smi` run, when the GPU list changes (the index, name or power limit range of a GPU), or once they are 10 minutes old.
- A GPU discovery that comes back empty keeps the last good `gpu.governor` block in `NodeHardware`, with its `mechanism`, `presets`, `current` and `baseline`, or after a restart the block `NodeHardware` stores, so the presets the controller manager plans with do not drop out for a reconcile. The governor control plans only with a discovery that answered: until one does, a GPU preset is not written (result `error`, with the warning, when a tool failed) and a restore waits.
- `presets` and `epp.available` do not depend on the governor the node runs now. amd-pstate-epp lists only `performance` in `energy_performance_available_preferences` while the governor is `performance` and its full set (`default`, `performance`, `balance_performance`, `balance_power`, `power`) under `powersave`; under `performance` discovery publishes and plans with the full set, so `balanced` and `efficiency` are `applied` there before any write and stay so after one.
- Hardware P-states (the `hwp` row of the mapping) come from the `hwp` flag of `/proc/cpuinfo`, or from an `energy_performance_preference` file under `intel_pstate` or `intel_cpufreq`, which the kernel creates only with HWP.
- `writable` comes from an `access(2)` write probe on the governor files discovery found, which writes nothing. It catches a read-only `/sys` mount and a non-root agent; a root agent passes it for every file, so an attribute the driver refuses shows only when the agent writes it. NVIDIA has no file to probe: `writable` is true while `nvidia-smi` answers.
- `baseline` is the state a restore puts back: per group of CPU policies that share a governor, preference and boost state (`policies` in the kernel's list form, such as `0-63`), and per GPU, with `recordedAt`. It follows every discovery until the agent's first governor write, so a change an operator makes before writes are on is what a restore puts back. From that write it stays fixed until a restore, also across a restart: the agent reads it back from its own `NodeHardware` and never records over it a state it may have set itself.
- A node without cpufreq, or whose policies have no `scaling_governor`, publishes no CPU governor block; one without any of the frequency files publishes no landmarks.

## Governor control

The agent sets the governor presets of its `NodeTwin`, `spec.cpu.governor` and `spec.gpu.governor`, only when `GOVERNOR_WRITES` is `true` (`governorControl.reconcile`, `cmd/agent/governor_control.go`). `pkg/governor` maps each preset to the native writes of the node's driver or GPU family; the agent writes them and reports the outcome in `status.controlStatus.cpuGovernor` and `gpuGovernor`, with the native setting in `applied` (such as `powersave epp=balance_power`, `high`, `manual sclk_max=1680` or `-lgc 345,1575`). `applied` names only what is in force after the write: the preset's native words when it is `applied`, `applied-unverified` or `equivalent`; after a write that failed, the part of them that stayed, `mixed` when the policies, devices or GPUs differ, and nothing when none of it stayed.

Order in a reconcile: the CPU governor, then the CPU cap or the DVFS fallback (which writes `scaling_max_freq` and works under any governor); the GPU governor, then the GPU cap.

| Mechanism | How the agent writes | How it reads back |
|---|---|---|
| CPU (`cpufreq`) | every policy's `scaling_governor`, then `energy_performance_preference` where the row sets one (never under `performance`, which the kernel rejects), then boost when the spec names it: `cpufreq/boost`, the inverted `intel_pstate/no_turbo`, or each policy's `boost` (the global `cpufreq/boost` is turned on first when it is off) | each attribute right after its write |
| AMD GPU (`amdgpu-sysfs`) | `power_dpm_force_performance_level` of every device, by bus id, as root; `efficient` then writes `s 1 <MHz>` to `pp_od_clk_voltage`, waits until the file prints its table again, and writes `c`: the kernel takes one command per write. The devices go in lockstep, so they share each wait. | the level file; the `OD_SCLK` maximum for a ceiling |
| NVIDIA GPU (`nvidia-smi`) | `nvidia-smi -i <pci bus id> -lgc` or `-lmc`; `-rgc` and `-rmc` only for a lock in the agent's own record, so an operator's lock is never reset | none: a lock has no getter. The result is `applied-unverified` until three busy samples of the clock query (event reasons without GPU idle) show the clocks within the lock, 2 % of slack |

Outcomes:

| Result | When | Then |
|---|---|---|
| `applied`, `equivalent` | written and read back; `equivalent` when the preset has no native state of its own here (a fallback word, or the vendor default) | the next reconcile checks the setting still holds |
| `applied-unverified` | NVIDIA locks issued, not yet seen in use | turns `applied` after the busy samples |
| `unsupported` | the family cannot express the preset (nothing is written), the driver rejects the value (`EINVAL`, `EOPNOTSUPP`, `EBUSY`; amdgpu answers `EINVAL` for a level its firmware refuses, such as `high` on MI300X), an `nvidia-smi` lock whose output says `not supported` whatever its exit code (the tool prints that as a warning, `Treating as warning and moving on.`, and exits 0; the lock is not recorded), the HTTP control mode or a pool agent | no retry for 30 min unless the intent changes |
| `not-applied` | the readback differs right after the write, or at the first check after it: a silent no-op, or a value an emulated driver reverts at its next tick | no retry for 30 min unless the intent changes |
| `refused` | `EACCES`, `EPERM`, `EROFS`, or an `nvidia-smi` permission error | `NodeHardware` `writable: false`; no retry until the agent restarts |
| `drift` | a checked setting changed later: another writer | applied again at most every 5 min (`governorReapplyEvery`); a level back at `auto` on AMD is a GPU reset and is applied again at once, without counting |
| `contended` | the third drift within 30 min | no more writes for that component until the intent changes |
| `disabled` | `GOVERNOR_WRITES` is `false`, or `SIMULATE_ONLY` | discovery only |
| `restored` | the field disappeared, or `GOVERNOR_WRITES` was turned off, and the baseline went back | |
| `error` | the mechanism could not run: a missing tool, a table that never printed | tried again after 5 min |

On NVIDIA, when a command of a GPU's plan ends anything but applied, such as `-lmc` refused after `-lgc` took for `low` or `peak` on Ada, the locks the plan set before on that GPU are reset (`-rgc`, `-rmc`), so the GPU is left as before the plan and the message says so. A reset that fails is named in the message, and its lock stays in the agent's record, so a later restore resets it.

NVIDIA locks are issued again every reconcile while a locked GPU has persistence mode Disabled (a driver that unloads may forget them), and every 5 min otherwise.

### Restore

- When a field disappears (the controller manager's `GOVERNOR_CONTROL` turned off, the node left the profile that sets it, the `NodeTwin` is gone, or its spec could not be read for longer than `SPEC_READ_TIMEOUT`, 5 min by default, after which caps are relaxed too) the agent writes the baseline back once, only the attributes that differ from it, and only when it changed something since the baseline. A restarted agent knows that from the last result in the `NodeTwin` status. Boost goes back only when the agent wrote it, also when only the `boost` field disappears. NVIDIA restore resets the agent's own locks.
- When the agent runs with `GOVERNOR_WRITES` `false` after an earlier run changed a component, it writes the baseline back once, by the same rules, also while the field is still in the spec; that is the only write it makes, and later reconciles report `disabled`.
- On SIGTERM or SIGINT, with `GOVERNOR_RESTORE_ON_EXIT` `true` (the default), the agent stops reconciling and restores before it exits, within the pod's termination grace period. A rolling update of the agent therefore puts the baseline back and the new agent applies the preset again a reconcile later. SIGKILL and an OOM kill restore nothing; the baseline in `NodeHardware` stays for the next start. DVFS ceilings are not restored on exit.
- When there is nothing to restore, the governor status the agent wrote is removed with the field, also one an earlier run of the agent wrote.
- A restarted agent whose `NodeHardware` is gone, after an earlier run changed a component, cannot trust the state it sees: the GPU baseline is the vendor default (`auto` on AMD; an NVIDIA lock stays `unknown`), and the CPU baseline is the state seen at that start, with a warning, because the driver's default governor is unknowable.

The pod spec is unchanged: governor writes use the `/host-sys` mount, `runAsUser: 0` and the privileges the DVFS fallback already uses. An agent without them gets `refused`.

## CPU cap

The agent enforces CPU power intent with this backend order (`cmd/agent/main.go`):

1. Resolve the desired CPU cap:
   - use `packagePowerCapWatts` when present,
   - otherwise resolve `packagePowerCapPctOfMax` to watts (`resolveCPUCapFromPct`), `pct` of the range's maximum clamped to the range, from the first range known:
     1. the node's RAPL files (`constraint_0_max_power_uw` and `constraint_0_min_power_uw` of the package zones, `readRAPLPackageCapRangeWatts`), one package's range; when the cap goes to an HTTP control backend, which takes the node's total, the range of every package together,
     2. when the cap goes to an HTTP control backend as `rapl.set_power_cap_watts` (`TELEMETRY_CPU_CONTROL=http`, `TELEMETRY_CPU_CONTROL_MODE` not `dvfs`), the CPU package cap range of the hardware catalog for the node's CPU model, times its socket count (`cpuCapRangeFromCatalog`): per socket, the TDP at the top and the low end of the cTDP range, or 0.55 x TDP without one, at the bottom ([Hardware catalog](Hardware-Catalog), [CPU power model](CPU-Power-Model)). It is the range the simulator models the node's sockets with, so a pool agent driving the simulator's KWOK nodes gets a watt cap where it used to throttle. The model and the socket count are read from the node's labels as the simulator reads them: `joulie.io/hw.cpu-model`, else NFD's `feature.node.kubernetes.io/cpu-model.name`, and `joulie.io/hw.cpu-sockets` alone. Never from `/proc/cpuinfo`, which a pool agent reads from its own host.
2. If watts are available, try RAPL first (`rapl.set_power_cap_watts` via the HTTP control backend, or the host RAPL files, `applyRAPLPackageCap`).
3. If RAPL is unavailable or fails, switch to the DVFS fallback controller. A percent cap whose watts an HTTP backend refuses keeps the DVFS percent throttle (`dvfs.set_throttle_pct`) instead.
4. If percentage intent cannot be resolved to watts, apply the DVFS percent fallback (`dvfs.set_throttle_pct`) when available.
5. If RAPL becomes available again later, restore the DVFS throttle and return to RAPL mode. Over HTTP the agent sends `dvfs.set_throttle_pct` with 0 after the first watt cap a backend accepts, and again after each throttle it sends, since the backend keeps a throttle beside the watt cap: a throttle sent for a percent cap, by this agent or by one before an upgrade, would otherwise hold the node below its cap.

The log line `resolved cpu cap from pct` names the range and its source for every node. When the range came from the catalog, the CPU message of `NodeTwin.status.controlStatus` names it too, for example `RAPL package cap applied: 640.00W for 60.00%, range from the hardware catalog AMD_EPYC_9654: 2 sockets x 320.00-360.00W`. A CPU missing from the catalog, or a node without the `joulie.io/hw.cpu-sockets` label, keeps the DVFS percent fallback.

Over HTTP, `capWatts` of `rapl.set_power_cap_watts` is the node's CPU total, which the simulator splits evenly over the sockets; a cap written to the RAPL files applies to each package. The digital twin budgets a percent cap the same way, clamped up to the bottom of the cap range (`cpuCappedPowerW`, [Digital twin model](Digital-Twin-Model#node-tdp-and-the-capped-budget)).

A cap in watts is clamped to each RAPL zone's `constraint_N_max_power_uw` before it is written (`raplConstraintMaxUW`): the kernel masks a larger value to the register's width, which on hardware wraps to a small cap.

The backend in use is exported as `joulie_backend_mode{mode=none|rapl|dvfs}`.

### DVFS fallback control loop

When the DVFS fallback is active (`Controller`, `pkg/agent/dvfs/dvfs.go`), each reconcile tick:

1. Read the observed package power (from RAPL energy deltas in host mode, or the HTTP telemetry source).
2. Smooth it: `ema = alpha * observed + (1-alpha) * ema`, with `alpha` = `DVFS_EMA_ALPHA`.
3. Compute hysteresis thresholds around the desired cap: `upper = cap + DVFS_HIGH_MARGIN_W`, `lower = cap - DVFS_LOW_MARGIN_W`.
4. Update the consecutive counters: `aboveCount` if `ema > upper`, `belowCount` if `ema < lower`.
5. Act only when a counter reaches `DVFS_TRIP_COUNT`: above trip, raise the throttle by `DVFS_STEP_PCT`; below trip, lower it by `DVFS_STEP_PCT`.
6. Enforce a cooldown: no new action before `DVFS_COOLDOWN` since the last one.

The hysteresis and the temporal damping together prevent oscillation. `DVFS_MIN_FREQ_KHZ` is the floor frequency of the throttle.

Actuation:

- host mode writes the cpufreq `scaling_max_freq` files, throttling a fraction of the CPUs according to `throttlePct`;
- HTTP mode sends `dvfs.set_throttle_pct` to the simulator or backend endpoint. The throttle is normalized as `throttlePct` (0 to 100) to stay portable across heterogeneous CPUs.

Throttle state and actions are exported as `joulie_dvfs_throttle_pct`, `joulie_dvfs_above_trip_count`, `joulie_dvfs_below_trip_count` and `joulie_dvfs_actions_total{action=throttle_up|throttle_down}`.

## GPU cap

The agent resolves `NodeTwin.spec.gpu.powerCap`, computes `capWattsPerGpu` from `capPctOfMax` when needed (`resolveGPUCapPerDevice`), applies `gpu.set_power_cap_watts` through the HTTP control backend or the host backend (`applyGPUIntent`, `cmd/agent/main.go`), and writes `applied`, `blocked`, `error` or `none` in `NodeTwin.status.controlStatus.gpu`. The same cap goes to every GPU of the node. If no backend supports the node, the result is `blocked`, not a silent success. Failures are reported per node, so one node does not break the control loop.

The host backends are vendor-aware:

- **NVIDIA** (`applyNvidiaGPUCap`, `cmd/agent/main.go`): `nvidia-smi -pl` runs only for a GPU whose current limit, rounded to whole watts, differs from the cap. The limit comes from this reconcile's listing, so a limit the driver put back after a reset is set again. The listing, `nvidia-smi --query-gpu=index,power.min_limit,power.max_limit,power.limit,power.draw,name,power.default_limit --format=csv,noheader,nounits`, also gives the range and the default limit: `NodeHardware` publishes `power.default_limit` as `gpu.capRangePerGpu.defaultWatts`, and `maxWatts` there when the tool prints a token such as `[N/A]` or a value outside the range. A GPU whose `power.min_limit`, `power.max_limit` or `power.limit` prints a token instead of a number, such as `[N/A]` or `[Not Supported]` on a vGPU guest or a GeForce laptop, has no settable power limit and is never written. On a node with no other GPU, an absolute and a percent cap both end `blocked`, backend `none`, with a message naming the GPUs and the tokens, and `NodeHardware` has no `gpu.capRangePerGpu` and `controlAvailable: false`. On a mixed node the other GPUs are capped: the result is `applied`, its message names the GPUs left out, and `NodeHardware` takes the range and control from the first GPU with a settable limit and names the others in `gpu.warnings`. A `-pl` that fails, or whose output says `not supported` (`nvidia-smi` prints that as a warning and can exit 0), is `error` naming the GPU, while the other GPUs are still capped.
- **AMD** (`applyAmdGPUCap`, `cmd/agent/amdgpu.go`; amdgpu sysfs, no tool): the cap range is `power1_cap_min` to `power1_cap_max` of each GPU's amdgpu hwmon device under `/host-sys/bus/pci/devices/<pci bus id>/hwmon/`, the bound the driver enforces. `power1_cap_default` is not read: the driver sets it from the cap in force whenever it initialises the GPU, so after a resume or a reset it reads the agent's own last cap, and `defaultWatts` is `maxWatts`. `power1_cap` is written in whole watts only for a GPU whose cap differs, and read back: a write the driver refuses or drops is `error` naming the bus id, while the other GPUs are still capped. A device whose `power1_cap` reads 0, the secondary die of a package such as the second GCD of an MI250X, is listed and counted, so `gpu.count` matches the allocatable `amd.com/gpu`, but never written: the driver refuses its writes with `EINVAL`, and the cap of its primary holds the whole package; `NodeHardware` then publishes `gpu.powerDomains`, the GPUs that hold a limit, and an amdgpu device without `power1_cap`, such as the integrated GPU of an APU, is not counted as a GPU. The driver refuses these reads while a GPU is runtime suspended or in reset, and sets its cap again when it resumes; the agent then uses the cap and range it last read or wrote (`lastAmdgpuCaps`), and a GPU it has never read gets the cap resolved from the others, the write waking it. This needs a root agent and a writable `/host-sys`, which the chart gives.
- **Intel** (`host-intel`, `cmd/agent/intelgpu.go`; i915 or xe sysfs, no tool): a GPU is a PCI function under `/host-sys/bus/pci/devices/` with vendor `0x8086`, a display (`0x03`) or processing accelerator (`0x12`) class, a `driver` link naming `i915` or `xe` where there is one, and a hwmon device named `i915` or `xe` with a sustained limit (PL1): `power1_max` under i915; under xe the first of `power1_max` (card) and `power2_max` (package), which is `power2_max` on Flex and Max from Linux 6.10. The drivers register that hwmon for discrete GPUs only, so an integrated GPU is neither capped nor counted. The cap range is at most `power<N>_rated_max`, the default limit the ABI bounds a write to, with no known minimum: the hardware clamps a limit to bounds sysfs does not show. The cap is written in whole watts, never above `power<N>_rated_max`, only for a GPU whose limit differs, and read back: a limit the hardware clamped, or a failed write, is `error` naming the bus id, while the other GPUs are still capped. A GPU without `power<N>_rated_max` (xe with firmware mailbox limits, such as Battlemage) has no known range and is never written; a node whose GPUs all lack it reports `blocked`. The burst limit (`power<N>_cap` on xe) is never written. The model comes from the PCI device id for the Flex and Max GPUs, else from Intel's `gpu.intel.com/product` label.

## Cap results and status writes

The agent exports what it reports in the API, so an alert needs no `NodeTwin` read and still sees a write the API server refused (`cmd/agent/cap_metrics.go`):

- `joulie_agent_cap_result{node,component,result}` (`recordCapResult`): the result in effect is `1`, the others `0`; all four results are set at every reconcile, also when the status write is skipped because nothing changed. A pool agent removes the series of a node it stops controlling (`forgetNodeCapMetrics`).
- `joulie_agent_status_write_errors_total{node,object}` (`recordStatusWriteError`): a refused write of the status subresource counts even when the agent's fallback write of the object is accepted, since that write leaves the status as it was. A `NodeTwin` the controller manager has not created yet counts nothing.

## Performance to eco transition

The transition is split between the controller manager, which decides whether a node may downgrade, runs the safeguard checks and publishes desired state and the scheduler-facing labels, and the agent, which enforces whatever desired state is published for its node and never bypasses the safeguards on its own. The goal is that no node drops to eco while it still runs workloads that require performance supply. The guard's steps are on [Policy algorithms](Policy-Algorithms#downgrade-guard).

Step by step:

1. The policy plans `performance -> eco` for node `N`.
2. The controller manager evaluates the safeguard on `N`: it classifies the active pods from their workload-class annotations and detects whether performance pods still run on `N`.
3. If performance pods are present, the controller manager keeps the desired profile `eco` and sets `NodeTwin.status.schedulableClass` to `draining`.
4. The agent reconciles: it sees the desired state in `NodeTwin.spec` and enforces it through the configured backend.
5. On later reconcile ticks the controller manager checks the safeguard again.
6. When no blocking performance pods remain, the controller manager keeps profile `eco` and sets `schedulableClass` to `eco`, and the agent enforces the new target at its next reconcile.

The state machine (`pkg/controller/fsm/fsm.go`):

```mermaid
stateDiagram-v2
    [*] --> ActivePerformance

    ActivePerformance --> DrainingPerformance: defer
    ActivePerformance --> ActiveEco: allow

    DrainingPerformance --> DrainingPerformance: still blocked
    DrainingPerformance --> ActiveEco: unblocked
    DrainingPerformance --> ActivePerformance: re-plan perf

    ActiveEco --> ActivePerformance: plan perf
```

| Condition | Meaning |
|---|---|
| `defer` | the policy plans eco and the node still has performance pods (count above 0) |
| `allow` | the policy plans eco and the node has no performance pods |
| `still blocked` | a later check still finds blocking pods |
| `unblocked` | a later check finds none, so eco can be committed |
| `re-plan perf`, `plan perf` | the policy needs performance supply from the node |

In `DrainingPerformance` the controller manager publishes eco as desired state, sets `schedulableClass` to `draining`, and keeps the performance caps in the spec, so the agent does not throttle the running performance pods. The scheduler extender filters the node out for performance pods, so no new performance work lands on it. Eco is committed when the performance pod count reaches 0. The behaviour is defer-until-safe, with no forced eviction, which avoids an abrupt performance loss for pods that require performance nodes and keeps the transition deterministic and auditable through the controller manager's and the agent's metrics and logs (`joulie_policy_node_state`, `joulie_policy_state_transitions_total`).

The agent stays simple on purpose: it enforces the latest published target, while the controller manager owns the logic of when a target is safe to publish.
