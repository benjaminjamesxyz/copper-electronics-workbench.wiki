# Copper — electronics design workbench

**Copper** is an offline desktop application for electronics design calculations: **228 calculators** across 34 domains, driven by a Rust computation engine with a Flutter desktop frontend (Linux, Windows, macOS). Every calculator has labeled inputs with units and valid ranges, a worked example with independently derived results, the formula, stated assumptions, cited primary sources, and an explanatory vector diagram.

> These are engineering estimates with documented assumptions — not certification, not a SPICE substitute, not a replacement for manufacturer data.

## Feature areas

| Area | Calculators | Wiki page |
|---|---|---|
| DC & AC circuits | `dc.*` `ac.*` | [DC](DC) · [AC](AC-impedance-and-resonance) |
| Power & converters | `power.*` `converters.*` | [Power](Power-electronics) · [Converters](Power-converters) |
| RF & signals | `rf.*` `signals.*` `timing.*` | [RF](RF-design) · [Signals](Signal-integrity) · [Timing](Timing-and-interfaces) |
| Magnetics & cores | `magnetics.*` `cores.*` | [Magnetics](Magnetics-and-transformers) · [Cores](Magnetic-cores) |
| Semiconductors & analog | `diodes.*` `bjt.*` `mosfet.*` `opamps.*` `precision.*` | [Diodes](Diodes) · [BJT](Bipolar-junction-transistors) · [MOSFET](MOSFETs) · [Op-amps](Op-amps) · [Precision](Precision-analog) |
| Batteries, motors, protection | `batteries.*` `motors.*` `protection.*` | [Batteries](Batteries) · [Motors](Motors-and-actuators) · [Protection](Protection) |
| Sensors, measurement, data | `sensors.*` `measurement.*` `data.*` | [Sensors](Sensors) · [Measurement](Measurement-and-metrology) · [Data](Digital-and-data-conversion) |
| PCB, thermal, EMC, control | `pcb.*` `thermal.*` `emc.*` `control.*` | [PCB](PCB-design) · [Thermal](Thermal-design) · [EMC](EMC-and-shielding) · [Control](Control-loops) |
| Optics, logic, passives, noise, cables, transients, oscillators, filters, noise | `opto.*` `logic.*` `passives.*` `noise.*` `cables.*` `transients.*` `oscillators.*` `filters.*` | [Opto](Optics-and-photodetection) · [Logic](Digital-logic-design) · [Passives](Passive-components) · [Noise](Noise) · [Cables](Cables-and-connectors) · [Transients](Transients) · [Oscillators](Oscillators) · [Filters](Filters) |

## Pages

- [[Getting Started]] — prerequisites, run, package, verify
- [[Using the App]] — catalog, forms, examples, error behavior
- [[Model Documentation]] — index of all 32 domain pages
- [[Illustrations]] — what the diagrams show (and don't)
- [[Architecture]] — engine protocol and frontend design
- [[Limitations]] — what these estimates are not

![Packaged application running the Peukert runtime calculator](img/desktop-expansion-packaged.png)

*The packaged Linux app computing `batteries.peukert_runtime` fully offline.*
