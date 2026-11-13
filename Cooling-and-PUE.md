# Cooling and PUE

What Joulie computes about cooling and facility overhead, from which formulas, and which of their constants a source supports. Two places hold cooling models: the digital twin in the controller manager, which publishes a cooling stress score and an estimated PUE per node, and the tutorial `examples/06-cooling-pue`, which applies cooling models to simulated power traces offline. The simulator itself models no cooling power. Code references name the symbol first, then its file (see [Home](Home) for which code).

## The metric

Power Usage Effectiveness is defined by The Green Grid as

```text
PUE = Total Facility Energy / IT Equipment Energy
```

with total facility energy including power delivery (switchgear, UPS, batteries) and cooling (chillers, CRACs), and IT equipment energy the servers, storage and network (The Green Grid, "PUE: A Comprehensive Examination of the Metric", WP#49, 2012, Figure 1) [TGG-WP49]. PUE is a ratio of energies over a period; a value computed from instantaneous power is an approximation of it. ISO/IEC 30134-2 standardises the same KPI; its text was not read for this wiki.

## Cooling stress in the digital twin

`computeCoolingStress` (`pkg/controller/twin/twin.go`):

```text
tempMultiplier = 1 / max(0.5, 1 - (ambient - 20) x 0.02)       (1 when the ambient is unknown)
coolingStress  = clamp(measuredPower / nodeTDP x tempMultiplier x 100, 0, 100)
```

| Constant | Value | Source |
|---|---|---|
| Reference ambient | 20 °C | assumed |
| Slope | 0.02 per °C | assumed |
| Floor of the denominator | 0.5 (multiplier at most 2, reached at 45 °C) | assumed |
| Normaliser | node TDP: sockets x the maximum of the CPU cap range per socket, plus GPU power domains x the maximum of the GPU cap range (`nodeTDP` in `Compute`, `pkg/controller/twin/twin.go`) | the node's reported ranges, else the catalog ([Hardware catalog](Hardware-Catalog)) |

The ambient is the most local facility reading the twin has: node inlet, then cooling zone, then outdoor. Any reading counts, 0 °C and below included; with none the ambient is unknown and the multiplier is 1. Facility metrics are off by default (`ENABLE_FACILITY_METRICS=false`), so the multiplier is usually 1. When `nodeTDP` is 0 (no hardware information) the score is 0: the twin emits no stress signal rather than a fabricated one.

The score is normalised against the uncapped TDP, not against the capped budget, because the cooling system is sized for the hardware that is installed, not for the cap applied to it. A cap lowers the measured power and so the cooling stress, which is the intended behaviour. Each degree above the 20 °C reference shrinks the denominator by 0.02, so warm air makes the same watts cost more cooling effort; below 20 °C the multiplier drops below 1.

| Ambient | Multiplier |
|---|---|
| unknown | 1.000 |
| 15 °C | 0.909 |
| 20 °C | 1.000 |
| 25 °C | 1.111 |
| 30 °C | 1.250 |
| 40 °C | 1.667 |
| 45 °C and above | 2.000 |

Example: the reference node of [Digital twin model](Digital-Twin-Model#reference-node) (node TDP 2320 W) drawing a measured 1160 W at 25 °C scores 1160 / 2320 x 1.111 x 100 = 55.6; with an unknown ambient it scores 50.0.

The score is an algebraic proxy, O(1) per node, with no CFD or thermal RC simulation. The website's digital twin page calls it deliberately conservative (it overestimates stress relative to real cooling capacity), since its job is to rank nodes for the scheduler, not to predict temperatures; no source or measurement supports that claim. There is no cooling model interface and no alternative implementation: a higher-fidelity thermal model means changing `computeCoolingStress`.

The scheduler extender reads the score: `(100 - coolingStress) x 0.15` is one term of its node score ([Scheduler scoring](Scheduler-Scoring#scoring-formula)).

## Estimated PUE

`EstimatedPUE` in `Compute` (`pkg/controller/twin/twin.go`):

```text
estimatedPUE = 1.05 + coolingStress / 100 x 0.35
```

so 1.05 at zero stress and 1.40 at full stress; the reference node at cooling stress 55.6 reports 1.05 + 0.556 x 0.35 = 1.24. **Both bounds are assumed**: the code comment calls 1.05 "best-case datacenter overhead" and 1.40 "stressed cooling, high overhead" without a source. For scale, the industry's average annual PUE in 2024 was 1.56, a survey average rather than a bound [UPTIME-2024]. The value restates the cooling stress on a PUE scale; it is not a measurement, and the scheduler does not read it.

## The simulated facility

The simulator varies the outdoor ambient as a sinusoid: base `SIM_FACILITY_AMBIENT_TEMP_C` 20 °C, amplitude `SIM_FACILITY_TEMP_AMPLITUDE_C` 5 °C, period `SIM_FACILITY_TEMP_PERIOD_H` 24 h (`facilityBaseAmbientTempC`, `facilityTempAmplitudeC`, `facilityTempPeriodH` in `main`, `simulator/cmd/simulator/main.go`); the experiments' installers set 22 °C, 8 °C and 600 s (`SIM_FACILITY_AMBIENT_BASE_C`, `SIM_FACILITY_AMBIENT_AMPLITUDE_C`, `SIM_FACILITY_AMBIENT_PERIOD_SEC`, `experiments/02-heterogeneous-benchmark/scripts/03_install_components.sh`). These are test signals, not weather data.

## Cooling models of example 06

`examples/06-cooling-pue/02_apply_cooling_models.py` applies five parametric models to an IT power trace, plus an optional Modelica model compiled to an FMU.

| Model | Form | Class |
|---|---|---|
| Air-cooled CRAH | `PUE = 1.30 + 0.015 x (T_out - 15)`, clamped to 1 to 3 | `AirCooledCRAH` |
| Hot and cold aisle containment | `PUE = 1.15 + 0.010 x (T_out - 15)`, clamped to 1 to 2.5 | `HotColdAisle` |
| Direct liquid cooling | 75 % of the heat to liquid at COP 20, the rest to air at `1.10 + 0.005 x dT` | `DirectLiquidCooling` |
| Immersion | heat removed at COP 25 less 0.02 per °C, plus 2 % overhead | `ImmersionCooling` |
| Free cooling | all free below 18 °C (PUE 1.02), all mechanical above 28 °C (`1.25 + 0.012 x dT`), linear in between | `FreeCooling` |

**Every constant of the parametric models is assumed**: the script names no source, and the "typical PUE" ranges in its docstrings are not cited.

The FMU model, `cooling_models/DXCooledAirsideEconomizer.mo`, is adapted from the Lawrence Berkeley National Laboratory Modelica Buildings Library example `Buildings.Applications.DataCenters.DXCooled.Examples.DXCooledAirsideEconomizer` [LBL-BUILDINGS]. The upstream example models an air-cooled DX system with an airside economizer for a data center room with a 500 kW internal heat gain, three modes (free cooling, partially mechanical, fully mechanical), a TMY3 weather file for Chicago O'Hare, four compressor stages of nominal COP 3, and a supply air setpoint of 291.13 K (about 18 °C). The example's README lists what Joulie's adaptation replaced (weather reader by an outdoor temperature input, fixed load by the IT power trace) and what it kept.

## What is not modelled

- No cooling power in the simulator's energy: the energy of a run is IT energy (CPU and GPU) only.
- No power supply losses ([PSU efficiency](PSU-Efficiency)).
- No chassis airflow, fan curves or hotspot sensors in the node thermal model ([CPU power model](CPU-Power-Model#telemetry-and-temperature)).
