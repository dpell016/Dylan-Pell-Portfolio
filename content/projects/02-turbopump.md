---
slug: turbopump
title: Project Turbopump
subtitle: Electric-drive propellant pumps, from first principles to first prints
tag: TM-01
role: Sole designer
org: Personal project
period: 2026 - Present
status: active
order: 2
featured: true
did: Designing electric-drive propellant pumps for an 8.8 kN engine
outcome: First-cut LOX pump, sizing tool, first prints
selected: true
summary: >
  Designing electric-drive propellant pumps for an 8.8 kN LOX/ethanol engine, solo and from first principles.
skills:
  - Turbomachinery design
  - Requirements derivation
  - Cavitation and NPSH analysis
  - Rotordynamics
  - Parametric CAD (Python / CadQuery)
  - Test planning and safety engineering
---

## The problem

[Clementine](clementine.html) is pressure-fed: heavy GN2 and tanks, and tank pressure
caps engine performance. I am designing electric-driven pumps instead, the approach
Rocket Lab flies on Rutherford, working back from Clementine's 8.8 kN, 600 psig engine.
This is the pump end of a turbopump; turbine drive is a later phase.

## Constraints

- Solo and from first principles: every number derived and cited
- LOX service: cavitation, compatibility, and oxygen cleanliness (CGA G-4.1, ASTM G93)

## Design decisions

- **Derived the requirements myself.** $\dot{m} = F/(I_{sp}\,g_0)$ gives 441 m of head for
  LOX and 806 m for ethanol, 30 to 44 kW of shaft power. Doing it myself caught a units
  error on the data sheet I was given.
- **Electric drive, two independent pumps.** Far simpler than a gas-generator turbine,
  and LOX and ethanol want different speeds.
- **No inducer.** LOX at its boiling point gives negative suction margin. Instead of
  adding the hardest part to machine, I set a requirement: pad the LOX tank to 3 to 4 bar.
- **Semi-open impeller.** 20,000 rpm, 83.6 mm, six blades. A closed impeller's 1.4 mm
  passages cannot be machined or inspected for oxygen cleanliness.
- **Balanced axial thrust.** About 15 kN on the impeller, cut to a few hundred newtons with
  a back wear ring and six balance holes. Shaft critical speed sits at 3.3x running speed.

## What I built

- Parametric pump CAD in Python (CadQuery): change one input and every part regenerates
- A sizing tool that runs engine data to impeller geometry and cavitation margin, and
  flags designs that cannot be machined
- First 3D-printed parts, in dry fit

## Validation

- Second-method checks caught three errors: a wrong-radius thrust estimate (8 kN was
  really 15 kN), a volute 2.6x too big, and a motor 200x too small ($P = \tau\,\omega$).
- The 3D prints caught three bugs the math missed, including an impeller resting on its
  blade tips. All fixed in CAD.
- Water test plan: affinity laws scale water results to LOX at about 4% of full power,
  with abort criteria. Rig cost: roughly 600 to 1,100 dollars.

## Status

Not in metal yet. The ethanol pump's 0.7 mm exit width is too narrow to machine; the fix
depends on which motor I source. Next: source the motor, machine aluminum, run the water
test.
