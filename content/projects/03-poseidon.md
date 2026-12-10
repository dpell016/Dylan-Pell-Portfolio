---
slug: poseidon
title: Project Poseidon
subtitle: N₂O / Ethanol Liquid Bipropellant Rocket
tag: FS-02
role: Lead Fluid Systems Engineer
org: Highlander Space Program, UC Riverside
period: 2025 - 2026
status: complete
order: 3
featured: true
did: Built the pressure vessel and integrated feed system
outcome: 7,340 ft, 1st at FAR-OUT 2025
selected: true
summary: >
  Built the pressure vessel and feed system for UCR's first liquid rocket: 7,340 ft, 1st at FAR-OUT 2025.
skills:
  - Pressure vessel fabrication
  - Structural analysis
  - Feed system integration
  - Cold flow and static fire testing
  - Design for manufacture
hero: poseidon/static-fire.jpg
hero_caption: Static fire test campaign.
results:
  - label: Competition result
    value: 1st place, Most Efficient Liquid Engine
  - label: Event
    value: 2025 FAR-OUT Competition
  - label: Flight altitude
    value: 7,340 ft
images:
  - file: poseidon/pressure-vessel.jpg
    caption: The pressure vessel I built and fabricated.
  - file: poseidon/feed-system.jpg
    caption: Integrated fuel and oxidizer feed system.
  - file: poseidon/hero.jpg
    caption: Poseidon on the launch rail before flight.
  - file: poseidon/flight.jpg
    caption: Launch. The vehicle reached 7,340 ft.
---

## The problem

UCR's first liquid bipropellant rocket, with no heritage hardware, data, or test
procedures. As Lead Fluid Systems Engineer I built the pressure vessel and designed,
built, and validated the feed system.

## Constraints

- Fixed competition deadline
- Student budget and shop
- People standing near a pressurized structure

## Design decisions

- **Nitrous oxide.** Self-pressurizing at about 700 to 750 psi, which removed a whole
  subsystem. The catch, pressure that shifts with temperature, is why
  [Clementine](clementine.html) moved to LOX.
- **Double-checked the vessel analysis (not mine) before building.** Hoop stress,
  $\sigma_h = pr/t$, is twice axial and sets the wall. Sized to maximum expected pressure plus margin, checked with von Mises.
- **Feed lines sized to the engine's inlet condition**, with orifice flow and line losses
  on every run.

## What I built

The pressure vessel, fabricated with our manufacturing team, and the fuel and oxidizer
feed system: lines, valves, and interfaces.

## Validation

Leak checks, then cold flow, then static fire, then flight: 7,340 ft and 1st place for
Most Efficient Liquid Engine at the 2025 FAR-OUT competition.

> The flight vessel was drilled the night before hot fire with a jig I made on the spot.
> See [Bulkhead Drill Jig](drill-jig.html).

## What I would do differently

More sensors. We proved it worked, not *how* it worked. Clementine's dense
instrumentation is the fix.
