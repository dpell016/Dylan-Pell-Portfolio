---
slug: clementine
title: Project Clementine
subtitle: LOX / Ethanol Liquid Bipropellant Rocket
tag: FS-03
role: Vice President; previously Lead Fluid Systems Engineer
org: Highlander Space Program, UC Riverside
period: 2026 - Present
status: active
order: 1
featured: true
did: Led the P&ID for a cryogenic LOX/ethanol fluid system
outcome: Installed on the test wall
selected: true
summary: >
  Led the P&ID for a cryogenic LOX and ethanol fluid system, from component selection and
  pressure schedule through installation on the test wall.
skills:
  - P&ID architecture
  - Cryogenic fluid systems
  - Pneumatics and regulators
  - Instrumentation and DAQ
  - Hazard analysis
hero: clementine/hero.jpg
hero_caption: The LOX and ethanol fluid wall, partway through assembly.
images:
  - file: clementine/pid-draft-5.png
    caption: An early draft of the P&ID, iteration 5.
  - file: clementine/pid-draft-6.png
    caption: Iteration 6.
  - file: clementine/pid-draft-7.png
    caption: Iteration 7, as the architecture converged.
  - file: clementine/test-wall.jpg
    caption: Drafting the fluid wall layout on a plank of wood, before the real build.
---

## The problem

[Project Poseidon](poseidon.html) ran on nitrous oxide, which pressurizes itself. Liquid
oxygen does not. It has to be pushed, so the pressurization system became something I had
to design rather than inherit.

I led the P&ID and did most of the design, with the fluids team contributing. I sized the
lines and pressure drops, selected the pneumatics, valves, and regulators, set the pressure
schedule, defined the interfaces between pressurization, propellant, and ignition, presented
weekly to the team, and installed the result on our test wall. The P&ID belongs to
Highlander Space Program.

## Constraints

- **One pressurant source.** A single GN2 bottle feeds both valve actuation and the tanks.
- **Cryogenic propellant.** LOX brings material, thermal, and trapped-volume hazards.
- **Student build.** Off-the-shelf parts, limited machining, and rotating operators who need
  to run it safely without deep context.
- **Every test is hazardous.** The system has to be safe and legible, not just correct.

## Design decisions

### Constant tank pressure from a draining bottle

As the GN2 bottle empties, its pressure falls:

$$ \frac{p_1 V}{T_1} = \frac{p_2 V}{T_2} $$

A single spring regulator **droops** with it, so tank pressure, and therefore chamber
pressure, would drift during a test. I used **two-stage regulation**: a spring regulator
sets the dome pressure of a dome-loaded regulator. The dome regulator references that steady
pressure across a large diaphragm, so its outlet stays flat as the bottle drains and flow
varies.

### Sizing the pressurant lines

At checkout the GN2 line pressure drop was over budget. Instead of raising supply pressure,
I traced it to undersized tubing. From Darcy-Weisbach and continuity,

$$ \Delta p = f \, \frac{L}{D} \, \frac{\rho v^{2}}{2}, \qquad v = \frac{4Q}{\pi D^{2}} $$

$$ \Delta p \;\propto\; \frac{1}{D^{5}} $$

At fixed flow, pressure drop scales with the **inverse fifth power** of diameter, so one tube
size up fixes it at the source. Upsizing brought the drop back inside budget. Fittings and
bends were added as minor losses, with the friction factor from Reynolds number:

$$ \Delta p_{\text{total}} = \sum f \frac{L}{D}\frac{\rho v^{2}}{2} + \sum K \frac{\rho v^{2}}{2}, \qquad Re = \frac{\rho v D}{\mu} $$

### A relief valve on every isolable section

Trapped LOX that warms expands roughly 860 times from liquid to gas. I walked the P&ID and
put a relief valve on every volume that two valves could seal off. The rule: no operator
sequence, right or wrong, can create a sealed volume with no relief path.

### A gauge and a transducer at every node

The **transducer** feeds the DAQ for live monitoring and post-test data. The **gauge** works
without power or software, so an operator can check state by eye. When they disagree, you
know immediately whether it is a sensor fault or a real anomaly, which decides whether you
safe the stand or keep working.

### Igniter propellant split

A small bleed of each propellant feeds the torch igniter. It is sized as an orifice,

$$ \dot{m} = C_d \, A \sqrt{2 \rho \, \Delta p} $$

large enough for reliable ignition without disturbing flow to the main injector.

## What I built

A complete pressurization, propellant, and ignition system: GN2 supply with two-stage
regulation, fuel and oxidizer run tanks, pneumatic poppet valves, a torch igniter feed,
relief on every isolable section, and instrumentation at each node. It is installed on our
test wall and is the stand the team now tests on.

## Validation

1. **Bench tests** of each regulator, valve, and transducer before integration.
2. **System pressure checks**, comparing measured drops to the sizing model.
3. **Fix and re-test**: the GN2 line drop was found here, corrected, and confirmed.

## What I would do differently

Build the pressure-drop budget before buying tubing. I had the
[sizing tool](sizing-tool.html) that would have caught the undersized run on paper and
saved a rework cycle. Analysis is cheapest before you buy the fittings.
