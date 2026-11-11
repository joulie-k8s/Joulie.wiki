# Policy algorithms

How the controller manager plans which nodes supply `performance` capacity and which supply `eco`: the reconcile flow, the policies `static_partition`, `queue_aware_v1` and `rule_swap_v1` in `pkg/controller/policy/`, the per-family split of performance slots (`PerformanceSet`, `pkg/controller/policy/policy.go`) and the downgrade guard (`ApplyDowngradeGuards`, `pkg/controller/fsm/fsm.go`). The website's [Controller Manager](https://joulie-k8s.github.io/Joulie/main/docs/architecture/controller-manager/) and [Policy Algorithms](https://joulie-k8s.github.io/Joulie/main/docs/architecture/policies/) pages say when to use each policy; the variables are in the [configuration reference](https://joulie-k8s.github.io/Joulie/main/docs/getting-started/05-configuration-reference/#policy-configuration). Code references name the symbol first, then its file (see [Home](Home) for which code).

## Demand classification

A pod's demand class comes from its `joulie.io/workload-class` annotation: `performance` when the pod carries `joulie.io/workload-class: performance`, `standard` (the default) with no annotation or `joulie.io/workload-class: standard`. A standard pod can run on any node; the scheduler's adaptive scoring steers it toward eco when performance nodes are congested ([Scheduler scoring](Scheduler-Scoring#adaptive-performance-pressure-relief)).

## Reads, writes and leader election

All reads (nodes, pods, `NodeHardware`, `NodeTwin`) come from an informer cache maintained by a controller-runtime manager, so a reconcile touches the API server only when it writes. The pod informer keeps only the fields the policy needs (node name, node selector, affinity, annotations, phase, and the GPU requests and limits of each container); the rest of the container specs and the statuses are dropped before they reach memory. Writes carry the `joulie-controller-manager` field manager and are skipped when nothing changed.

The reconcile loop and the facility poller run as manager runnables: they start once the cache has synced and, with `LEADER_ELECT=true` (Helm `controllerManager.leaderElection.enabled`), only on the holder of the `joulie-controller-manager` lease. Leader election is off by default, which matches the single replica the chart deploys.

## Reconcile flow

1. Read nodes matching `NODE_SELECTOR` (chart default: `joulie.io/managed=true`).
2. Ignore reserved (`RESERVED_LABEL_KEY`) and unschedulable nodes.
3. Build a normalized hardware view:
   - prefer `NodeHardware`,
   - otherwise derive hardware identity from node labels and allocatable resources (see [Hardware view without NodeHardware](#hardware-view-without-nodehardware)),
   - take the GPU count from `NodeHardware`, else from the node's labels and GPU resources; the family split and the caps both read it, so a node is a GPU node for both or for neither ([Shared and partitioned GPUs](https://joulie-k8s.github.io/Joulie/main/docs/hardware/gpus/#shared-and-partitioned-gpus)),
   - resolve CPU and GPU models against the inventory.
4. Build the demand view from active pods: performance-constrained, eco-constrained, unconstrained.
5. Sort eligible nodes by name. The order does not choose performance nodes; only `rule_swap_v1` depends on it.
6. Run the policy (`POLICY_TYPE`: `static_partition`, `queue_aware_v1`, or the debug policy `rule_swap_v1`). The policy also gets the facility snapshot of the reconcile (`policy.Facility`: the grid carbon intensity with its signal, IT and cooling power, ambient, zone, rack and inlet readings, each known or not), from the same poll the twins read. No policy reads it yet, so it changes no plan; a carbon-aware policy will.
7. For planned `performance -> eco` transitions, run the [downgrade guard](#downgrade-guard): publish `profile=eco` as desired state, and set `NodeTwin.status.schedulableClass` to `draining` while performance pods are still present.
8. Persist desired state through `NodeTwin.spec` (caps and, with governor control on, governor presets) and update the `joulie.io/power-profile` node label.

`static_partition` and `queue_aware_v1` decide how many nodes stay in `performance`; the per-family split decides which nodes those are.

The three outputs mean different things:

- `NodeTwin.spec` expresses the desired target state for enforcement,
- the `joulie.io/power-profile` node label expresses the current power profile,
- `NodeTwin.status.schedulableClass` expresses the transition state, `draining` included, for the scheduler extender.

## Performance node selection

`static_partition` and `queue_aware_v1` compute a performance slot count `hp_count` and pass it to `PerformanceSet`:

1. Group the eligible nodes into hardware families (`NodeFamily`, `pkg/controller/policy/policy.go`): `gpu:<model>` when the node has GPUs, otherwise `cpu:<model>`.
2. Raise `hp_count` to the number of families and cap it at the number of nodes.
3. Give every family one slot. Each further slot goes to the family with the largest `size / (2 * slots + 1)`, ties to the smaller family key (the Sainte-Lague divisor method). A family never gets more slots than it has nodes.
4. Within a family, fill the slots with nodes whose current `joulie.io/power-profile` label is `performance` first, then by node name.

Properties:

- every family keeps performance capacity in proportion to its size, and at least one node,
- house monotone: when `hp_count` changes by one, exactly one node changes profile,
- a reconcile at constant demand moves no node, because nodes already in `performance` are kept first,
- the result does not depend on the order of the input node list.

Example: the exp02 5k inventory (`experiments/02-heterogeneous-benchmark/configs/cluster-nodes-5k.yaml`, 5000 nodes in 8 families) with 1000 performance slots (`STATIC_HP_FRAC=0.2`) keeps a fifth of every family in `performance`:

| Family | Nodes | Performance |
|---|---|---|
| h100-nvl | 1450 | 290 |
| h100-sxm | 730 | 146 |
| l40s | 850 | 170 |
| mi300x | 240 | 48 |
| w7900 | 730 | 146 |
| cpu-highcore | 250 | 50 |
| cpu-highfreq | 250 | 50 |
| cpu-intensive | 500 | 100 |

The standalone simulator calls the same `PerformanceSet`.

The controller manager exports the split after the downgrade guard as `joulie_policy_family_nodes{family}` and `joulie_policy_family_performance_nodes{family}`, both reset every reconcile, so a draining node counts as not performance.

## Hardware view without NodeHardware

When `NodeHardware` is not available yet, the controller manager derives a best-effort hardware view:

- from labels such as `joulie.io/hw.cpu-model`, `joulie.io/hw.gpu-model`, `joulie.io/hw.gpu-count`, GPU feature discovery's `nvidia.com/gpu.product` (without its `-MIG-<profile>` and `-SHARED` suffixes) and `nvidia.com/gpu.count`, and Intel's NFD rule labels `gpu.intel.com/product` and `gpu.intel.com/device.count`,
- and from allocatable GPU resources: whole GPUs, MIG devices, AMD partitions and shared replicas (`nvidia.com/gpu`, `amd.com/gpu`, `nvidia.com/mig-<profile>`, `amd.com/cpx_nps4`, `nvidia.com/gpu.shared`, ...).

That keeps simulator-first and bootstrap scenarios working without making `NodeHardware` a hand-authored prerequisite.

## `static_partition`

Goal: a deterministic fixed split.

1. `hp_count = round(N * STATIC_HP_FRAC)`, with `N` the number of eligible nodes.
2. Pick the performance nodes with the [per-family split](#performance-node-selection), which raises `hp_count` to the number of families and caps it at `N`.
3. Remaining nodes go to `eco`.

It is deterministic and stable over time unless the node set changes, and keeps about `STATIC_HP_FRAC` of every hardware family in `performance`, at least one node per family.

## `queue_aware_v1`

Goal: adapt the performance node count to the current performance-only pressure.

Inputs: `N`, the eligible nodes; `P`, the performance-sensitive pods cluster-wide that are running or pending, so performance pods still waiting for a node raise the demand; `QUEUE_HP_BASE_FRAC`, `QUEUE_HP_MIN`, `QUEUE_HP_MAX`, `QUEUE_PERF_PER_HP_NODE`. Every Pending performance pod counts, including one that more performance nodes would not help (an unsatisfiable constraint, an image pull); `QUEUE_HP_MAX` bounds the effect. The downgrade guard counts running pods only.

1. `base = round(N * QUEUE_HP_BASE_FRAC)`.
2. `need = ceil(P / QUEUE_PERF_PER_HP_NODE)`.
3. `hp_count = max(base, need)`.
4. Clamp `hp_count` to `[QUEUE_HP_MIN, QUEUE_HP_MAX]`.
5. Pick the performance nodes with the per-family split, which raises `hp_count` to the number of families and caps it at `N`.
6. Remaining nodes go to `eco`.

Properties: deterministic for a fixed `(N, P)` and the current profile labels; monotonic in `P`; bounded by the min and max limits, except that every family keeps at least one performance node; a change of `hp_count` by one moves exactly one node.

## `rule_swap_v1` (debug)

Goal: force visible state transitions for debugging.

1. Compute a phase from the wall clock and `RECONCILE_INTERVAL`.
2. Alternate which of the first two eligible nodes, in node-name order, is assigned `eco`.
3. The others stay `performance`.

It is for debugging only, not production.

## Downgrade guard

When the planned profile of a node is `eco`:

1. Count the active performance pods on that node.
2. If the count is above 0:
   - keep the desired profile `eco`,
   - set `NodeTwin.status.schedulableClass` to `draining`,
   - write the performance caps in `NodeTwin.spec` until those pods finish, so they are not throttled; this holds for a node leaving `performance` and for one already in `eco` that runs a performance pod,
   - record the transition as deferred in the FSM and the metrics (`joulie_policy_state_transitions_total{result="deferred"}`).
3. If the count is 0: keep the desired profile `eco` and set `schedulableClass` to `eco`.

The scheduler extender reads `schedulableClass` and filters `draining` nodes out for performance pods, as it does `eco` nodes, so no new performance work lands on a node during the transition; it applies no score penalty to draining nodes. Standard pods are not filtered. The guard defers until safe and never evicts. The state machine and its transition conditions are on [Agent control](Agent-Control#performance-to-eco-transition).

## Why this model

- The scheduler gets a clear supply signal from node labels.
- The policy can evolve independently of the host control implementation: the controller manager decides what each node should be, and the agent decides how to apply the controls on that node, so policy logic stays portable while actuator details stay node-local.
- Transitions are auditable and safer than an instant downgrade.
