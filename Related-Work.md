# Related work

The lines of research Joulie's energy-aware scheduling builds on, and what Joulie combines from them. The website's [Energy-Aware Scheduling](https://joulie-k8s.github.io/Joulie/main/docs/architecture/energy-aware-scheduling/) page gives the pipeline; [Scheduler scoring](Scheduler-Scoring) and [Digital twin model](Digital-Twin-Model) give what the code computes. The citations below were carried over from the website page and have not yet been read for this wiki, so each is listed on [Sources](Sources) without a reading date.

## Energy measurement

**Kepler** (Amaral et al., 2023) [KEPLER-ICPE23] attaches eBPF probes to kernel scheduling events and reads hardware energy counters to split node-level power into per-container contributions, with no hardware modification or hypervisor-level instrumentation. Joulie reads Kepler's node counters as one of its node power sources (`NODE_POWER_PRESET=kepler` or `kepler-legacy`, [Telemetry inputs](Telemetry-Inputs#the-queries)); a pod's workload class comes from its annotation, not from Kepler.

**RAPL** (David et al., 2010) [RAPL-2010] is Intel's hardware interface for reading and capping CPU and DRAM energy. It exposes per-socket energy counters and power limits through MSRs. Joulie's agent reads RAPL for node-level telemetry and writes RAPL power limits for cap enforcement ([Agent control](Agent-Control#cpu-cap)).

## Data center energy modeling

Dayarathna et al. (2016) [DAYARATHNA-2016] survey energy consumption models for data centers: thermal models, workload-dependent cooling, and facility-level power distribution. Joulie's cooling stress and PSU stress scores are simplified parametric models in this tradition, evaluated in O(1) per node instead of by CFD simulation ([Cooling and PUE](Cooling-and-PUE), [Digital twin model](Digital-Twin-Model#psu-stress)).

## Energy-proportional computing

Barroso and Holzle (2007) [BARROSO-2007] argued that servers should draw power in proportion to their utilization, and noted that real servers are far from it: an idle server still draws 50 to 60 % of peak power. The website cites this as the motivation for consolidating work onto fewer, busier nodes and capping the others, rather than spreading load evenly.

## Power-aware scheduling

Fan, Weber and Barroso (2007) [FAN-2007] showed that the aggregate power of warehouse-scale computers can be managed by budgeting at the cluster level, and that statistical multiplexing of power across many machines allows significant oversubscription of power capacity. Joulie's PSU stress score measures rack power against a provisioned capacity in the same spirit, but the scheduler does not read it yet ([Scheduler scoring](Scheduler-Scoring#pue-and-facility-signals)).

## Digital twins for data centers

Patel, Bash and Sharma (2003) [PATEL-2003] proposed using thermal models to guide server placement in data centers. Joulie carries the idea to Kubernetes: its digital twin is a parametric model embedded in the controller manager, updated from telemetry every reconcile and read by the scheduler extender at every scheduling decision.

## Kubernetes scheduling

Burns et al. (2016) [BURNS-2016] trace the evolution from Borg through Omega to Kubernetes, from a monolithic scheduler to an extensible, API-driven one. Joulie's scheduler extender uses that extensibility: it takes part in the standard scheduling cycle through HTTP hooks, without forking or replacing kube-scheduler.

## What Joulie combines

Energy measurement, power-aware scheduling and thermal modeling have mostly been addressed separately. Joulie puts them in one Kubernetes-native feedback loop:

1. RAPL and NVML readings, as OpenTelemetry metrics or through Kepler, give node-level power; Kepler adds per-container attribution.
2. A digital twin turns that power and the facility readings into per-node scores, cooling stress and PSU stress among them, that estimate the facility-level impact of placement and not only IT power.
3. The scheduler extender scores each node for the pod at hand against its capped budget, with the cooling stress term standing in for marginal facility overhead. It does not weight power by PUE.

The website claimed that no existing Kubernetes scheduler plugin combines real-time eBPF energy telemetry, a digital twin with facility-stress modeling and workload classification in one scheduling pipeline. No survey of scheduler plugins backs that claim on this wiki. [Scoring Formula Validation](https://joulie-k8s.github.io/Joulie/main/docs/experiments/scoring-formula-validation/) tests the formula at scale; its results do not stand yet, and it is being redone.
