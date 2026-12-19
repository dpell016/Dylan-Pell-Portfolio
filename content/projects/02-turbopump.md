---
slug: turbopump
title: Project Turbopump
subtitle: Electric-drive propellant pumps for an 8.8 kN engine
tag: TM-01
role: Sole designer
org: Personal project
period: 2026 - Present
status: active
order: 2
featured: true
did: Designing electric pumps for a LOX/ethanol engine, solo.
outcome: LOX pump designed, first parts printed
summary: >
  Designing electric-drive propellant pumps for an 8.8 kN LOX/ethanol engine, solo and from first principles.
skills:
  - Turbomachinery design
  - Cavitation and NPSH analysis
  - Rotordynamics
  - Parametric CAD (Python / CadQuery)
results:
  - label: Impeller speed
    value: 20,000 rpm
  - label: Shaft power
    value: 30 to 44 kW
  - label: Status
    value: First 3D prints in dry fit
---

## Problem

[Clementine](clementine.html) is pressure-fed: its tanks are heavy, and tank pressure caps
engine performance. Pumps remove that limit.

## Key decisions

- **Electric drive**, far simpler than a gas-generator turbine.
- **Semi-open impeller**, because a closed one's 1.4 mm passages cannot be machined or
  inspected for oxygen cleanliness.
- **Balanced axial thrust**, cut from about 15 kN to a few hundred newtons.

## Status

Not in metal yet. The 3D prints caught three bugs the math missed, all fixed in CAD. Next:
source the motor, machine aluminum, run the water test.
