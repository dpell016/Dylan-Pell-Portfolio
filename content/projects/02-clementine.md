---
slug: clementine
aliases: [sizing-tool]
title: Project Clementine
subtitle: LOX / Ethanol Liquid Bipropellant Rocket
tag: FS-03
role: Vice President; previously Lead Fluid Systems Engineer
org: Highlander Space Program, UC Riverside
period: 2026 - Present
status: active
order: 2
featured: true
did: Led the P&ID for a cryogenic LOX/ethanol fluid system.
outcome: Now the team's test stand
summary: >
  Led the P&ID for a cryogenic LOX/ethanol fluid system, now the team's test stand.
skills:
  - P&ID architecture
  - Cryogenic fluid systems
  - Instrumentation and DAQ
  - Hazard analysis
  - Python
  - MATLAB
hero: clementine/hero.jpg
hero_caption: The LOX and ethanol fluid wall, partway through assembly.
results:
  - label: Engine
    value: 8.8 kN LOX / ethanol
  - label: My part
    value: P&ID lead
  - label: Outcome
    value: Now the team's test stand
images:
  - file: clementine/pid-draft-7.png
    caption: An early P&ID draft, iteration 7. Highlander Space Program property.
  - file: clementine/test-wall.jpg
    caption: Laying out the fluid wall on a plank before the real build.
  - file: sizing-tool/hero.jpg
    caption: "My sizing tool: tank and line sizing with pressure drop."
  - file: sizing-tool/poppet-verification.jpg
    caption: "My poppet valve checker: hoop stress, force balance, thread shear."
---

## Problem

LOX does not pressurize itself like [Poseidon's](poseidon.html) nitrous, so Clementine
needed a pressurization system from scratch.

## Key decisions

- **Two-stage regulation** holds tank pressure flat as the GN2 bottle drains.
- **Relief on every isolable section**, because trapped LOX expands about 860 times as it
  warms.
- **A gauge and a transducer at every node** separate a bad sensor from a real anomaly.

## Sizing tool

I wrote a Python/MATLAB tool that cuts line sizing from hours to seconds. It traced high
GN2 pressure drop to undersized tubing. One size up fixed it.
