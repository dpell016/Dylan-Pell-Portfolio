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
  Built the pressure vessel and the integrated feed system for UCR's first liquid
  bipropellant rocket, which won Most Efficient Liquid Engine at FAR-OUT 2025.
skills:
  - Pressure vessel fabrication
  - Structural analysis
  - Feed system integration
  - Cold flow and static fire testing
  - Design for manufacture
hero: poseidon/hero.jpg
hero_caption: Poseidon on the launch rail before flight.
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
  - file: poseidon/static-fire.jpg
    caption: Static fire test campaign.
  - file: poseidon/flight.jpg
    caption: Launch. The vehicle reached 7,340 ft.
---

## The problem

Poseidon was UC Riverside's first liquid bipropellant rocket, so there was nothing to
inherit: no feed system, no proven pressure vessel, no test procedure. As Lead Fluid Systems
Engineer I built the pressure vessel and designed, built, and validated the fuel and
oxidizer feed system.

## Constraints

- **No heritage.** No prior hardware or data to design against.
- **Competition deadline.** Testing had to finish by a fixed date.
- **Student budget and shop.** Everything had to be buildable with the tools we had.
- **People near a pressurized structure.** Safety margin was not optional.

## Design decisions

### Nitrous oxide removed the pressurization system

N₂O pressurizes itself, with a vapor pressure near 700 to 750 psi at room temperature. That
removed a whole subsystem and let the team focus on the engine, structure, and feed path.
The cost: tank pressure, and so engine performance, shifts with the weather. That is why the
next vehicle, [Project Clementine](clementine.html), moved to separate pressurization.

### Checking the pressure vessel

I did not originate the vessel's structural analysis, but I double-checked it before we
built. As a thin-walled cylinder ($r/t > 10$), hoop stress is twice axial stress, so hoop
governs wall thickness:

$$ \sigma_{h} = \frac{p r}{t}, \qquad \sigma_{a} = \frac{p r}{2 t}, \qquad
   t \;\ge\; \frac{p_{\text{design}} \, r}{\sigma_{y} / FS} $$

Design pressure came from maximum expected operating pressure plus margin, not nominal, and
the combined stress was checked against yield with von Mises:

$$ \sigma_{v} = \sqrt{\sigma_{h}^{2} - \sigma_{h}\sigma_{a} + \sigma_{a}^{2}} $$

### Designing the feed path

The feed system had to deliver both propellants at the right flow and pressure, sequence
safely through fill and fire, and seal. Orifices and lines were sized with

$$ \dot{m} = C_d \, A \sqrt{2 \rho \, \Delta p} $$

plus major and minor losses along each run, to confirm the engine saw its design inlet
condition.

## What I built

The pressure vessel, built and fabricated with the manufacturing team until it was flight
hardware, and the integrated fuel and oxidizer feed system: lines, valves, and interfaces
from tanks to engine.

## Validation

Each test step qualified the next:

1. **Leak and pressure checks** before any propellant.
2. **Cold flow**: propellant through the full feed path, no combustion, to prove flow rates,
   sequencing, and valves while mistakes are still cheap.
3. **Static fire**: the full engine, restrained.
4. **Flight**: 7,340 ft, and first place for Most Efficient Liquid Engine at the 2025 FAR-OUT
   Advanced Propulsion Rocketry Competition.

> The vessel that flew was drilled the night before the hot fire using a jig I designed and
> made on the spot. See [Bulkhead Drill Jig](drill-jig.html).

## What I would do differently

Instrument more. We proved the system worked, but more transducers would have shown *how*,
and given us data to design Clementine against instead of starting from scratch. Clementine's
dense instrumentation is a direct response.
