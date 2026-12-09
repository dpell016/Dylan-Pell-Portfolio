---
slug: copv
title: Composite Overwrapped Pressure Vessel Study
subtitle: Carbon fiber overwrap testing for higher tank pressure
tag: ST-01
role: General Member
org: Highlander Space Program, UC Riverside
period: 2024 - 2025
status: complete
order: 7
featured: true
did: Bulkheads, jig and carbon overwrap for a test vessel
outcome: Assessed higher tank pressure for Poseidon
summary: >
  Designed the bulkheads and drill jig for a small test vessel, then helped overwrap it in
  carbon fiber to see if a COPV could raise Poseidon's allowable tank pressure.
skills:
  - SolidWorks
  - Pressure vessel design
  - Carbon fiber composites
  - Composite layup
  - Design for manufacture
hero: copv/hero.jpg
hero_caption: Assembling the COPV test vessel.
images:
  - file: copv/bulkheads.jpg
    caption: The two bulkheads I designed in SolidWorks to cap the test vessel.
  - file: copv/layup.jpg
    caption: Wrapping carbon fiber around the test vessel.
  - file: copv/assembly.jpg
    caption: The assembled overwrapped test article.
---

## The problem

Higher tank pressure means higher chamber pressure and more thrust. The limit is the tank
wall: a thicker metal wall holds more pressure, but adds weight. Our small group set out to
see whether a composite overwrapped pressure vessel (COPV) could hold more pressure without
that penalty. I joined as a general member.

## Constraints

- **Not my lead.** I owned the CAD and shared the build and test with two teammates.
- **Student fabrication.** Everything had to be machined and assembled ourselves.
- **New process.** None of us had done carbon fiber layup, so the process was part of the test.
- **Pressurized test article.** Built and handled as a hazard.

## Design decisions

### A composite overwrap instead of a thicker wall

Hoop stress in a thin-walled vessel is

$$ \sigma_h = \frac{p\,r}{t} $$

In all-metal, more pressure means more $t$, and more mass everywhere. In a COPV a thin metal
liner seals the gas while carbon fiber carries most of the load in tension. Its strength to
weight is far higher, which is why flight vehicles use COPVs.

### Bulkheads and a drill jig

I designed two bulkheads in SolidWorks to cap a small test vessel, and a drill jig to locate
the fastener holes. The jig mattered most: hand-drilled holes would not line up twice. I used
the same reasoning later on the [Bulkhead Drill Jig](drill-jig.html) for Poseidon.

### Building the overwrap by hand

We wrapped one of two test vessels in carbon fiber and left the other bare for comparison, to
learn tensioning, fiber orientation, and layup firsthand.

## What I built

Two bulkheads and a drill jig, designed in SolidWorks, that made a small tube into a sealed,
testable vessel. With two teammates, I helped assemble the vessels and overwrap one.

## Validation

We pressurized both and compared the bare vessel to the overwrapped one, measuring how much
capacity the overwrap added instead of estimating it. That, plus what it took to build, is
what the program used to judge whether a COPV belonged on Poseidon.

## What I would do differently

Instrument the test more, to see how the overwrap carried load and not just where it ended up.

The bigger lesson: Poseidon did not get a COPV, but the carbon fiber skill stuck. We used it
to build lightweight housings for the exposed fluid components under the pressure vessel, on
the line to the combustion chamber, and those flew on [Project Poseidon](poseidon.html).
