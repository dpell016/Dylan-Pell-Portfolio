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
  A self-directed pump design for Clementine's 8.8 kN ethanol/LOX engine, electrically
  driven for now. Engine data to a first-cut LOX pump, a reusable sizing tool, and the first
  3D-printed hardware, with every number derived from first principles.
skills:
  - Turbomachinery design
  - Requirements derivation
  - Cavitation and NPSH analysis
  - Rotordynamics
  - Parametric CAD (Python / CadQuery)
  - Test planning and safety engineering
---

## The problem

[Project Clementine](clementine.html) is pressure-fed: GN2 pushes the propellants. That gas
and its vessels are dead weight, and tank pressure caps how hard the engine can run. I wanted
to see if I could pump instead, with two small motor-driven pumps, the electric pump-fed
approach Rocket Lab flies on Rutherford. I worked backward from the engine: 8.8 kN,
ethanol/LOX, 600 psig chamber pressure.

Strictly, a "turbopump" is spun by a turbine. I designed the pump end, which is the same
either way, driven by a motor for now. Turbine drive is a planned later phase.

## Constraints

- **First principles, alone.** No team, no inherited design. If I could not derive and cite a
  number, I did not use it.
- **Cryogenic oxygen service.** Compatibility, cavitation, and cleanliness held to
  oxygen-service standards (CGA G-4.1, ASTM G93).

## Deriving the requirements

From thrust and specific impulse to mass flow,

$$ \dot{m} = \frac{F}{I_{sp}\,g_0} $$

and from there to each pump: 441 m of head for LOX and 806 m for ethanol (which also feeds
the regen jacket), at 1.86 and 1.68 L/s, for 30 to 44 kW of shaft power. My mass flow
disagreed with the data sheet I was given. The sheet had a units error: it said lbm/s for a
number in kg/s. That set the rule for the project: derive it myself, then trust it.

## The architecture, and why

**Electric drive, not a gas-generator turbine.** Far simpler for one person to build and
control, and the pump end carries straight over to a turbine later.

**Two independent pumps, one per propellant.** LOX and ethanol want different speeds;
splitting them removes a whole class of compromise.

**No inducer.** LOX arrives at 90.2 K, its boiling point at one atmosphere, so at ambient
tank pressure the suction margin is negative and the pump would cavitate. The textbook fix,
an inducer, is the hardest part to machine. Instead I made a hard requirement to pad the LOX
tank to 3 to 4 bar, and deleted the riskiest part of the pump.

## The LOX pump

A 20,000 rpm, 83.6 mm semi-open centrifugal impeller: six blades, 25 degrees of backsweep,
Wiesner slip, and an inlet eye sized against cavitation, closing to the required 441 m.
Semi-open because a closed impeller with 1.4 mm passages cannot be machined or inspected at
student level, and oxygen cleanliness requires inspecting every wetted surface.

**Axial thrust** was the scary number: pressure on the back of the impeller pushing the
rotor into its housing. My first pass said about 8 kN; a later audit caught that I had used
the wrong radius, and it is closer to 15 kN. The fix holds either way: a back wear ring plus
six balance holes cut the residual to a few hundred newtons, easy for an angular-contact
bearing pair. The shaft's first bending critical is near 66,000 rpm, a 3.3x margin.

The pump is parametric CAD in Python (CadQuery): change one input and every part redraws and
exports to STEP and STL. A spreadsheet sizing tool with a few hundred live formulas runs the
full chain from engine data to impeller geometry, cavitation margin, and minimum tank
pressure, and flags un-machinable designs. It reproduces this pump exactly.

## Problems I caught and fixed

- **The ethanol pump passed analysis, then failed in geometry.** Its low specific speed drove
  the exit width to 0.7 mm, too narrow to machine. I laid out three options (spin faster, two
  stages, or partial emission) and gated the choice on which motor I can buy.
- **A cheap motor looked perfect.** A power check, $P = \tau\,\omega$, showed a hundred-dollar
  NEMA 17 was about 200 times undersized. The real target is 8 to 9 N·m continuous, an
  eVTOL-class inrunner.
- **Second-method checks.** Re-optimizing the inlet eye invalidated a blade wrap angle, so I
  redid it. A CAD review caught a volute 2.6 times too big. The thrust-radius error came from
  auditing the design doc against the sizing tool. None of them shipped.
- **The first 3D prints found three bugs the math missed:** a discharge bore that stopped
  short of the casing wall and pointed against the swirl, a bearing housing I never modeled,
  and an impeller sitting on its blade tips because the pocket floor was flat while the blades
  taper from 8 mm to 1.4 mm. In a semi-open pump that wall is part of the flow passage and
  must follow the blade profile. All three are fixed in the current CAD.

## Validation

I cannot hot-fire a LOX pump in a garage, so I wrote a water-similarity test program. It runs
the pump on water and scales results with the affinity laws, so water data predicts LOX
behavior. Staged correctly it needs about 4% of full power, the same approach ESA and
published LOX/methane electric-pump programs use. The procedure includes abort criteria and
containment, and the rig costs roughly 600 to 1,100 dollars in parts.

## Status and what is next

Done: the LOX pump design, the sizing tool, the test program, and first 3D-printed parts in
dry fit. Not done: nothing is in metal yet, and the ethanol pump waits on a motor choice.
Next: source the drive, fix the prints, machine the first aluminum, and run the water test.
