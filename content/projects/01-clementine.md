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
outcome: Now the team's test stand
selected: true
summary: >
  Led the P&ID for a cryogenic LOX/ethanol fluid system, now the team's test stand.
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

Poseidon's nitrous pressurized itself. LOX does not, so Clementine needed a
pressurization system designed from scratch. I led the P&ID and did most of the design:
line sizing, component selection, pressure schedule, subsystem interfaces, and
installation on the test wall. The P&ID is Highlander Space Program property.

## Constraints

- One GN2 bottle feeds both valve actuation and tank pressurization
- Cryogenic LOX: material, thermal, and trapped-volume hazards
- Student budget, and rotating operators who must run it safely

## Design decisions

- **Two-stage regulation.** One regulator droops as the bottle drains, so chamber
  pressure would drift mid-test. A spring regulator loads a dome regulator, which holds
  tank pressure flat.
- **Bigger GN2 lines, not more supply pressure.** Checkout showed too much pressure drop.
  At fixed flow, $\Delta p \propto 1/D^{5}$, so one tube size up fixed it at the source.
- **Relief on every isolable section.** Trapped LOX expands about 860 times as it warms.
  No valve sequence, right or wrong, can seal a volume with no relief path.
- **A gauge and a transducer at every node.** If they disagree, it is a sensor fault, not
  a real anomaly. That decides whether to safe the stand.
- **Igniter bleed sized as an orifice**, so the torch lights reliably without starving the
  main injector.

## What I built

The full pressurization, propellant, and ignition system: two-stage GN2 regulation, run
tanks, pneumatic poppet valves, torch igniter feed, relief protection, and DAQ
instrumentation.

## Validation

Bench-tested every component, then compared installed pressure drops to the sizing
model. The GN2 line problem was caught here, fixed, and re-verified.

## What I would do differently

Budget pressure drop before buying tubing. My own [sizing tool](sizing-tool.html) would
have caught it on paper.
