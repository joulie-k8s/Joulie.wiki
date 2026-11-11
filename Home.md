# Joulie wiki

This wiki holds the detail behind Joulie's models and components: how the hardware is described, the physics the simulator runs, the datasheets and papers each number comes from, how the synthetic workloads are generated, how each component computes what it writes, and the mechanism behind each setting. The user documentation at <https://joulie-k8s.github.io/Joulie/> says how to install, configure and use Joulie, and links here for the detail; this wiki says how it works, why its numbers are what they are, and which of them are still assumptions.

The simulator is Joulie's test bed for its behaviour: caps applied, placement, policies and governors. Its models are assumptions or fits to published data, with few measurements on real nodes (the GPUs' idle draw); every CPU core and every GPU does the same work per second whatever its model. Its energy figures therefore do not show what Joulie saves on real hardware. What meaningful experiments need is tracked in the milestone [Evidence-based evaluation](https://github.com/joulie-k8s/Joulie/milestone/1).

## Pages

| Page | What it covers |
|---|---|
| [Configuration notes](Configuration-Notes) | The mechanism and rationale behind the settings of the configuration reference: how each is read, why its default is what it is, and what fails when it is wrong |
| [Upgrade notes](Upgrade-Notes) | The mechanism behind each item of the v0.2 to v0.3 upgrade checklist, and the naming history of the controller manager |
| [CRD contracts](CRD-Contracts) | `NodeHardware` and `NodeTwin` field by field: who writes each field, what it means, the governor fields and policy rules, backend selection |
| [Agent control](Agent-Control) | Governor discovery and control, the CPU cap with its DVFS fallback, the GPU cap of each vendor, the performance to eco transition, the cap results the agent reports |
| [Policy algorithms](Policy-Algorithms) | Demand classification, the reconcile flow, `static_partition`, `queue_aware_v1` and `rule_swap_v1`, performance node selection, the downgrade guard |
| [Digital twin model](Digital-Twin-Model) | The measured power, node TDP and capped budget, power headroom, PSU stress and the twin's health signals |
| [Scheduler scoring](Scheduler-Scoring) | The extender's filter, its inputs, the marginal power estimate, the score formula and its constants, the fallbacks and what it does not weigh |
| [Telemetry inputs](Telemetry-Inputs) | The agent's telemetry and control backends, the HTTP formats, the OpenTelemetry contract and the queries of each preset, grid carbon intensity, diagnostics |
| [Hardware catalog](Hardware-Catalog) | Every CPU and GPU in `pkg/hwinv/assets/hardware.yaml`: TDP, cTDP, board power range, cores and clocks, the SPECpower curves and their tuning, with the vendor source of each value |
| [CPU power model](CPU-Power-Model) | The measured curve and analytic models, the throughput knee, RAPL cap enforcement, the 0.55 x TDP cap floor and what AMD publishes about it, telemetry and temperature |
| [GPU power model](GPU-Power-Model) | The capped board model, the parameters of each GPU family and how their claimed sources check out, cap settling, NVML averaging, the clock model of emulated nodes |
| [Governors](Governors) | CPU and GPU presets, the native settings per driver and GPU family, the kernel rules emulated nodes follow, and what is assumed about hardware-run governors |
| [GPU sharing and backends](GPU-Sharing-and-Backends) | How shared and partitioned GPUs are counted and capped, the emulated exposures, the commands and files of each vendor backend of the agent |
| [Hardware model limitations](Hardware-Model-Limitations) | What happens on hardware outside the catalog, what the models aim for, their known caveats and limitations |
| [Cooling and PUE](Cooling-and-PUE) | The PUE metric, the twin's cooling stress and estimated PUE, the simulated ambient, the cooling models of example 06 |
| [PSU efficiency](PSU-Efficiency) | 80 PLUS requirements at each load level; Joulie does not model PSU losses yet |
| [Workload generation](Workload-Generation) | `workloadgen`: arrivals, families, GPU counts, durations, utilisation, pods, work units, and which values a study supports |
| [Simulator time and work](Simulator-Time-and-Work) | Work units, base speed per core, job rates, the clocks of jobs, arrivals and physics, prefill and the measurement window |
| [Simulator modes](Simulator-Modes) | KWOK and standalone mode: node scope and hardware identity, the facility model and fake Prometheus endpoint, the standalone inventory, every HTTP endpoint |
| [Simulated cluster](Simulated-Cluster) | The k3s container, fake Nodes and emulated agents, every target and setting, telemetry modes, reloads, the dashboard, and how it differs from a real cluster |
| [Emulate mode](Emulate-Mode) | The node trees, the tick loop and FUSE views, the governor and clock files, builtin profiles, cluster specs, restarts, export, and the cost of a tick |
| [Scenario runs](Scenario-Runs) | What `plan` checks, what `scenario.sh` does for each variant, the scenario library in full, workload sources, assertions and run directories |
| [Hardware calibration](Hardware-Calibration) | `hwcalib`: the readings and setpoints of a sweep, steady windows, what is fitted and how, settling times, the fitted profile |
| [Simulator telemetry](Simulator-Telemetry) | Timestamps, resources and components, producer rules, events, run records, and how each compatibility exporter maps onto a real exporter's series |
| [Benchmark experiments](Benchmark-Experiments) | What experiments 01 to 04 ran, why their setup is what it is, and the longer reading of their results |
| [Governor exploration](Governor-Exploration) | The questions, acceptance rule, method and full results of experiment 05, governor presets as an energy dimension |
| [Related work](Related-Work) | The research lines Joulie's energy-aware scheduling builds on, and what it combines from them |
| [Audit](Audit) | Values without an official source and places where the code or the docs disagree with a source |
| [Sources](Sources) | Every source cited, with its link and what was read |

## Conventions

- **Sources.** A key in square brackets, such as [SPEC-01203], is listed on [Sources](Sources). Every number cites an official source (vendor datasheet, specification or tuning guide, a SPEC result, a paper) or says that it is assumed and where the code sets it. Preprints are marked as such.
- **Code references.** This wiki describes the model of Joulie's `main`, first released in v0.3.0-rc0. A reference names the symbol (function, constant or YAML key) and its file relative to the Joulie repository, with no line number, so it stays true when lines move.
- **Changes to the model.** `simulator/CHANGES.md` in the repository lists every change since v0.2.3 that moved the simulator's numbers and by how much. A page here that describes a model also names the rows of that file that touched it.
- **Plain prose and tables**, no marketing, no em or en dashes.

## Keeping it up to date

The wiki is a separate repository, so it cannot change in the pull request that changes the code. After a merge that changes a modelled value, the wiki page that describes the value is updated (the value, its symbol and file, its source, or its line on [Audit](Audit) when it has none). Closing an Audit item means citing a source for the value or changing the value to what a source says.
