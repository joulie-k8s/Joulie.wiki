# Upgrade notes

The website's [Upgrading](https://joulie-k8s.github.io/Joulie/main/docs/getting-started/06-upgrading/) page is a checklist for moving an installation from v0.2 to v0.3: what changed, and the setting or command to act on. This page holds the mechanism behind its items, under the same item names, and the naming history of the controller manager.

## Operator naming before v0.2.0

In Kubernetes an *operator* is a whole extension: custom resources plus the controllers that act on them. Joulie uses the word that way, so "the Joulie operator", or just "Joulie", is the whole system (CRDs, controller manager, agent, scheduler extender, kubectl plugin).

Releases before v0.2.0 called the controller manager "the operator", and its image, Deployment, values key, environment variables and metric names carried that name. v0.2.0 renamed them and kept the old image, values key, variable and metric names as aliases until v0.3.0, which removed them. The checklist item "Operator names" lists the replacements: the image `joulie-controller-manager` for `joulie-operator`, `NODE_POWER_*` for `OPERATOR_NODE_POWER_*`, `joulie_policy_*` for `joulie_operator_*`, and the chart values key `controllerManager` for `operator`.

## Before the upgrade

### Registry

Charts, images and the kubectl plugin are published under `registry.cern.ch/joulie`. Every tag up to 0.2.0 that was published under `registry.cern.ch/mbunino/joulie` exists under `registry.cern.ch/joulie` with the same digest, so pointing a values file at the new repository changes no image.

## Agents and caps

### Agents on tainted nodes

The agent DaemonSet tolerates every taint (`agent.tolerations: [{operator: Exists}]`). The node selector, not the taints, decides where it runs: agent pods appear on every node labelled `joulie.io/managed=true`, GPU nodes with their vendor's taint and dedicated pools included, and enforce the caps planned for them. A values file that lists the taints the agent may tolerate keeps it off the other managed nodes; those nodes are still planned, their caps are not enforced, and their `NodeTwin` reports `AgentReporting` `False`.

### Nodes without an agent

The condition `AgentReporting` is a new entry of `NodeTwin` `status.conditions`. Under a CRD installed before v0.3 the API server drops it on every write, which is why this item needs the new CRDs. The condition itself is described on the website's [configuration reference](https://joulie-k8s.github.io/Joulie/main/docs/getting-started/05-configuration-reference/#managed-nodes-without-an-agent) and in [Configuration notes](Configuration-Notes#managed-nodes-without-an-agent).

### CPU of GPU nodes

An eco GPU node gets no CPU cap: the CPU of a GPU node gets `PERFORMANCE_CAP_WATTS` whatever its profile, and only its GPUs take the eco cap, because capping the CPU of a GPU node slows the GPU data feed by more than it saves. `CPU_ECO_CAP_ON_UNCAPPABLE_GPU_NODES=true` gives the CPU caps of its profile to a GPU node whose `NodeHardware` reports no GPU control (`status.gpu.controlAvailable` false), such as an Intel GPU node whose GPUs show no default limit in sysfs, or NVIDIA boards whose power limits read `[N/A]`; without it such a node runs uncapped in eco.

### Twin GPU budget

The twin's `gpuCappedPowerW`, and with it `nodeCappedPowerW` and the power headroom, count a planned GPU cap only where it applies. On a node whose `NodeHardware` reports no GPU control, or whose GPU cap result is `blocked` or `error`, the GPU budget is `gpuTdpW`. Such eco nodes therefore show less headroom than before. The budget is described on the website's [Digital twin](https://joulie-k8s.github.io/Joulie/main/docs/architecture/digital-twin/#node-tdp-and-the-capped-budget) page.

### AMD GPU caps

The agent reads and caps AMD GPUs through their amdgpu hwmon files under `/host-sys` and runs no AMD tool. AMD GPU nodes therefore start publishing their cap range in `NodeHardware` (`gpu.capRangePerGpu`, `gpu.controlAvailable: true`), the controller manager plans with that range instead of the catalogue's, and the GPUs receive caps.

- **Privileges.** Writing the files needs a root agent and a writable `/host-sys`, which the chart gives; a pod spec changed to a read-only mount or a non-root user gets GPU control `error`.
- **Range.** The range is the driver's, `power1_cap_min` to `power1_cap_max`, so a 100 % cap can raise a Radeon with overdrive on above its default limit.
- **Count.** `gpu.count` counts the amdgpu PCI devices with a power cap. On a GPU split into partitions it is lower than the allocatable `amd.com/gpu`, and an APU's integrated GPU is not counted.
- **Two-die packages.** On a package such as an MI250X both dies count, while only the primary takes a cap, which limits the whole package: a per-GPU cap there applies to two `amd.com/gpu`. The agent publishes `gpu.powerDomains`, the GPUs that hold a limit, and the twin's GPU TDP and capped budget, the planned rack power and the extender's GPU estimate count those instead of `gpu.count`, so an MI250X node's GPU budget halves. Under an old CRD the API server prunes `gpu.powerDomains` and the budget stays doubled.

### GPU default limit

`NodeHardware` `gpu.capRangePerGpu.defaultWatts` is the NVIDIA driver's `power.default_limit`, which can be below `maxWatts`. It stays `maxWatts` on AMD, because the driver rewrites `power1_cap_default` with the cap in force, and where `nvidia-smi` prints no default within the range. Joulie does not read the field. The agent's inventory query now ends in `power.default_limit`, so a wrapper that answers for `nvidia-smi` must answer the longer query.

### Intel GPU caps

The agent caps Intel discrete GPUs through the sustained limit of their i915 or xe hwmon files under `/host-sys` (`power1_max`, or `power2_max` under xe on Flex and Max), with backend `host-intel`, and runs no Intel tool. Intel GPU nodes, which ended `blocked` with `no supported GPU backend detected` and ran uncapped in eco, start publishing their GPUs in `NodeHardware` (`gpu.vendor: intel`, `gpu.capRangePerGpu` up to `power<N>_rated_max`, `gpu.controlAvailable: true`) and receive the eco GPU cap.

- **Privileges.** As for AMD, this needs a root agent and a writable `/host-sys`, which the chart gives.
- **No rated maximum.** A GPU whose driver shows no `power<N>_rated_max` (xe with firmware mailbox limits, Flex under the out-of-tree i915) stays `blocked`.
- **GPU count without `NodeHardware`.** A node's GPU count is Intel's `gpu.intel.com/device.count` label where it is set, so a node whose device plugin runs with `shared-dev-num` above 1 counts its GPUs, not its `gpu.intel.com/i915` units.
- **Model key.** `GPU_PRODUCT_LABEL_KEYS` reads `gpu.intel.com/product` by default. A values file that sets its own list needs that key for an Intel node's model, such as `Flex_170`, to match the catalogue and to key `GPU_MODEL_CAPS_JSON` and `GPU_GOVERNOR_MODEL_PRESETS_JSON`.

### NVIDIA GPUs without a settable power limit

A GPU whose `power.min_limit`, `power.max_limit` or `power.limit` prints `[N/A]` or another token is never written: its GPU cap reports `blocked` instead of `error`, and `NodeHardware` names it in `gpu.warnings`. A node where one GPU's `-pl` fails still caps the others, and a `-pl` that prints `not supported` reports `error` instead of `applied`.

### Shared, partitioned and DRA GPU nodes

A node that exposes its GPUs as MIG devices (`nvidia.com/mig-<profile>`), renamed time-slicing or MPS replicas (`nvidia.com/gpu.shared`) or AMD partitions (`amd.com/cpx_nps4`), and a DRA node whose `nvidia.com/gpu.count` label or `NodeHardware` states GPUs, is a GPU node; so is a node that advertises Intel `gpu.intel.com/xe`, like one with `gpu.intel.com/i915`. In eco:

- its GPUs take `GPU_ECO_CAP_PCT_OF_MAX`, applied to each physical GPU and so to every MIG instance and replica on it;
- its CPU loses the eco CPU cap, as on every GPU node;
- the GPU governor applies when `GOVERNOR_CONTROL` covers GPUs.

In the performance split it counts in the family of its GPU model, `gpu:<model>`. The website's [GPU support](https://joulie-k8s.github.io/Joulie/main/docs/hardware/gpus/#shared-and-partitioned-gpus) page describes how each kind is recognised.

### GPU product suffixes

The controller manager, the agent and the simulator read `nvidia.com/gpu.product` without the `-MIG-<profile>`, `-MIG-INVALID` and `-SHARED` suffixes that GPU feature discovery appends. A single-strategy MIG node or a time-sliced node known only from its labels therefore matches the catalog, takes its GPU model's catalog values in the simulator, and joins the family of its GPU model. `GPU_MODEL_CAPS_JSON` and `GPU_GOVERNOR_MODEL_PRESETS_JSON` are keyed by the product without them, such as `NVIDIA-H100-NVL`.

### Extender GPU estimate

A pod that requests MIG devices, AMD partitions, shared replicas or `gpu.intel.com/xe` adds GPU watts to the scheduler extender's marginal estimate, a MIG device or partition by its share of a GPU. The estimate is described on the website's [Scheduler](https://joulie-k8s.github.io/Joulie/main/docs/architecture/scheduler/) page.

## Monitoring and examples

### Example dashboards

The four dashboards under `examples/` are gone. Each showed a subset of the dashboard the chart ships (`grafanaDashboard.enabled`), which now also holds the CPU frequency panel the DVFS one added. A copy imported into Grafana keeps working for as long as the metrics it reads do.

## Simulator

### Model values

A node the hardware catalogue matches takes its peak power, CPU cap range and GPU cap range from the catalogue: an H100 SXM caps between 300 and 700 W instead of 80 and 300 W, and two EPYC 9534 sockets peak at 560 W instead of 420 W. A variable or a node class key keeps the old value ([configuration reference](https://joulie-k8s.github.io/Joulie/main/docs/getting-started/05-configuration-reference/#simulator-power-limits)). A one-socket node with a measured curve draws half the two-socket curve. [CPU power model](CPU-Power-Model) and [Hardware catalog](Hardware-Catalog) give the catalogue values and their sources; `simulator/CHANGES.md` lists every change that moved the simulator's numbers.
