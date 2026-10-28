# Joulie wiki

This wiki holds the detail behind Joulie's models: how the hardware is described, the physics the simulator runs, the datasheets and papers each number comes from, and how the synthetic workloads are generated. The user documentation at <https://joulie-k8s.github.io/Joulie/> says how to use Joulie; this wiki says why its numbers are what they are, and which of them are still assumptions.

The simulator is Joulie's test bed for its behaviour: caps applied, placement, policies and governors. Its models are assumptions or fits to published data, with few measurements on real nodes (the GPUs' idle draw); every CPU core and every GPU does the same work per second whatever its model. Its energy figures therefore do not show what Joulie saves on real hardware. What meaningful experiments need is tracked in the milestone [Evidence-based evaluation](https://github.com/joulie-k8s/Joulie/milestone/1).

## Pages

| Page | What it covers |
|---|---|
| [Hardware catalog](Hardware-Catalog) | Every CPU and GPU in `pkg/hwinv/assets/hardware.yaml`: TDP, cTDP, board power range, cores and clocks, the SPECpower curves and their tuning, with the vendor source of each value |
| [CPU power model](CPU-Power-Model) | The measured curve and analytic models, the throughput knee, RAPL cap enforcement, the 0.55 x TDP cap floor and what AMD publishes about it, telemetry and temperature |
| [GPU power model](GPU-Power-Model) | The capped board model, the parameters of each GPU family and how their claimed sources check out, cap settling, NVML averaging, the clock model of emulated nodes |
| [Governors](Governors) | CPU and GPU presets, the native settings per driver and GPU family, the kernel rules emulated nodes follow, and what is assumed about hardware-run governors |
| [Cooling and PUE](Cooling-and-PUE) | The PUE metric, the twin's cooling stress and estimated PUE, the simulated ambient, the cooling models of example 06 |
| [PSU efficiency](PSU-Efficiency) | 80 PLUS requirements at each load level; Joulie does not model PSU losses yet |
| [Workload generation](Workload-Generation) | `workloadgen`: arrivals, families, GPU counts, durations, utilisation, pods, work units, and which values a study supports |
| [Simulator time and work](Simulator-Time-and-Work) | Work units, base speed per core, job rates, the clocks of jobs, arrivals and physics, prefill and the measurement window |
| [Audit](Audit) | Values without an official source and places where the code or the docs disagree with a source |
| [Sources](Sources) | Every source cited, with its link and what was read |

## Conventions

- **Sources.** A key in square brackets, such as [SPEC-01203], is listed on [Sources](Sources). Every number cites an official source (vendor datasheet, specification or tuning guide, a SPEC result, a paper) or says that it is assumed and where the code sets it. Preprints are marked as such.
- **Code references.** This wiki describes the model of Joulie's next release, in [PR #105](https://github.com/joulie-k8s/Joulie/pull/105); until it merges, `main` (`e451eab8`) differs as follows. For a CPU with a published cTDP range, a percent CPU cap resolves against a range that starts at the cTDP minimum instead of 0.55 x TDP. A socket cap below the catalog's minimum, or below `SIM_CPU_SOCKET_CAP_MIN_W` (120 W) where the catalog gives none, is raised to it instead of refused. `SIM_RAPL_CAP_MIN_W` defaults to 80 W instead of 0. The experiments' start at regime ([Simulator time and work](Simulator-Time-and-Work), "Starting at regime") does not exist yet. The items on [Audit](Audit) under "Fixed in the next release" differ too. A reference names the symbol (function, constant or YAML key) and its file relative to the Joulie repository, with no line number, so it stays true when lines move.
- **Changes to the model.** `simulator/CHANGES.md` in the repository lists every change since v0.2.3 that moved the simulator's numbers and by how much. A page here that describes a model also names the rows of that file that touched it.
- **Plain prose and tables**, no marketing, no em or en dashes.

## Keeping it up to date

The wiki is a separate repository, so it cannot change in the pull request that changes the code. After a merge that changes a modelled value, the wiki page that describes the value is updated (the value, its symbol and file, its source, or its line on [Audit](Audit) when it has none). When the next release's code is public, the note on `main` above goes. Closing an Audit item means citing a source for the value or changing the value to what a source says.
