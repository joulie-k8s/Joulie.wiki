# PSU efficiency

A server's power supply turns wall AC into the DC its components draw, and loses part of it as heat. Joulie does not model PSU losses yet: every power and energy figure of the simulator and the twin is the DC power of the CPUs and GPUs, and the wall power of a node is not modelled. The controller manager reads a whole-host reading only with `NODE_POWER_SCOPE=host` (`hw.host.energy` and `hw.host.power`, [Telemetry inputs](Telemetry-Inputs)), as a producer reports it. Ingesting wall power from BMCs, PSUs and PDUs (IPMI, Redfish) is tracked in [joulie-k8s/Joulie#103](https://github.com/joulie-k8s/Joulie/issues/103).

This page collects what the 80 PLUS certification requires of a PSU at each load, so that a future PSU model can cite it. The twin's PSU stress score is not a PSU model: it is the power of a rack as a fraction of an assumed 50 kW capacity ([Digital twin model](Digital-Twin-Model#psu-stress)).

## 80 PLUS

80 PLUS certifies the efficiency of computer and server power supplies at fixed shares of their rated load. The program is run by CLEAResult, which publishes the certification levels on its site [80PLUS-PROGRAM]; the [Wikipedia article](https://en.wikipedia.org/w/index.php?title=80_Plus) was used only as an index to find it. The program page states the base requirement: power supplies "80% energy efficient or greater" at 10, 20, 50 and 100 % of rated load, with a true power factor of 0.9 or higher [80PLUS-PROGRAM]. The levels, in order: 80 PLUS (Standard), Bronze, Silver, Gold, Platinum, Titanium, Ruby.

The tables below are CLEAResult's "What do the different PSU (power supply units) ratings mean?" page [80PLUS-RATINGS], read 2026-10-27. Efficiency is the minimum at that share of rated load; PFC is the minimum power factor where the page sets one. A dash means the page sets no requirement at that load.

### 115 V internal, non-redundant (desktops, workstations, non-redundant servers)

| Level | 10 % | 20 % | 50 % | 100 % |
|---|---|---|---|---|
| 80 PLUS | - | 80 % | 80 % (PFC 0.90) | 80 % (PFC 0.90) |
| Bronze | - | 82 % | 85 % (PFC 0.90) | 82 % |
| Silver | - | 85 % | 88 % (PFC 0.90) | 85 % |
| Gold | - | 87 % | 90 % (PFC 0.90) | 87 % |
| Platinum | - | 90 % | 92 % (PFC 0.95) | 89 % |
| Titanium | 90 % | 92 % (PFC 0.95) | 94 % | 90 % |
| Ruby | 91 % | 93 % (PFC 0.95) | 95 % | 91 % |

### 230 V EU internal, non-redundant

| Level | 10 % | 20 % | 50 % | 100 % |
|---|---|---|---|---|
| 80 PLUS | - | 82 % | 85 % (PFC 0.90) | 82 % |
| Bronze | - | 85 % | 88 % (PFC 0.90) | 85 % |
| Silver | - | 87 % | 90 % (PFC 0.90) | 87 % |
| Gold | - | 90 % | 92 % (PFC 0.90) | 89 % |
| Platinum | - | 92 % | 94 % (PFC 0.95) | 90 % |
| Titanium | 90 % | 93 % (PFC 0.95) | 95 % | 91 % |
| Ruby | 91 % | 94 % (PFC 0.95) | 96 % | 92 % |

### 230 V and 277 V internal redundant (data center)

This is the category of a typical rack server with redundant supplies. At 230 V the 10 % load figures below Titanium (Bronze to Platinum) are suggested, not required: the page states "230V - 10% efficiency criteria below Titanium are suggested" [80PLUS-RATINGS].

| Level | 10 % | 20 % | 50 % | 100 % |
|---|---|---|---|---|
| Bronze | 80 % (suggested at 230 V) | 82 % | 85 % (PFC 0.90) | 82 % |
| Silver | 82 % (suggested at 230 V) | 85 % | 89 % (PFC 0.90) | 85 % |
| Gold | 85 % (suggested at 230 V) | 88 % | 92 % (PFC 0.90) | 88 % |
| Platinum | 88 % (suggested at 230 V) | 90 % | 94 % (PFC 0.95) | 91 % |
| Titanium | 90 % | 94 % (PFC 0.95) | 96 % | 91 % |
| Ruby | 91 % (PFC 0.90) | 95 % (PFC 0.96) | 96.5 % (PFC 0.96) | 92 % (PFC 0.96) |

### 380 V DC, 800 V DC, 400 V and 480 V internal redundant

Power factor applies only to the 400 V and 480 V AC supplies.

| Level | 10 % | 20 % | 50 % | 100 % |
|---|---|---|---|---|
| Platinum | 88 % | 90 % | 94 % (PFC 0.95) | 91 % |
| Titanium | 90 % | 94 % (PFC 0.95) | 96 % | 91 % |
| Ruby | 91 % (PFC 0.90) | 95 % (PFC 0.96) | 97 % (PFC 0.96) | 92 % (PFC 0.96) |

Caveats on the source:

- The page shows each category twice, as a grid and as a list per load, and the two do not always agree (for example the list gives PFC 0.95 at 50 % for Bronze to Gold at 115 V, the grid 0.90). The tables above use the grid. The binding text is the program's test protocol, the "Generalized Internal Power Supply Efficiency Test Protocol" that the program page links; it was not read for this wiki.
- The page also lists a requirement at 5 % load for Ruby, not reproduced here, and a 115 V industrial category (Silver to Platinum at 10, 25, 50 and 100 %).

## What a PSU model would need

Certification gives a floor at up to four loads (the suggested 10 % figures aside), and in every row above no requirement exceeds the one at 50 % load; the curve of a given supply between those points is its own and is not published by the program. A model of wall power would need, per node: the supply's rating and level (or its measured curve), the number of supplies sharing the load (two supplies sharing it each run at half the share one would), and the DC load from the CPU and GPU models plus the components the simulator does not model (memory, fans, disks, NICs). None of these is in the catalog today.
