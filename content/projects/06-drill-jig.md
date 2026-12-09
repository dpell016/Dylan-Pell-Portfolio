---
slug: drill-jig
title: Bulkhead Drill Jig
subtitle: Overnight fixture design under a test deadline
tag: MF-01
role: Designer and machinist
org: Highlander Space Program, UC Riverside
period: 2025
status: complete
order: 6
featured: true
did: Designed and made a bulkhead drill jig overnight
outcome: Hot fire stayed on schedule
summary: >
  Designed and made a drill jig overnight to locate the pressure vessel's bulkhead holes so
  the scheduled hot fire could go ahead.
skills:
  - Fixture design
  - Machining
  - Geometric tolerancing
  - Rapid turnaround
hero: drill-jig/hero.jpg
hero_caption: The drill jig (blue) clamped on the pressure vessel.
images:
  - file: drill-jig/jig.jpg
    caption: The finished drill jig.
  - file: drill-jig/drilled-vessel.jpg
    caption: Bulkhead holes located on the pressure vessel.
---

## The problem

The night before we left to hot fire the rocket, the pressure vessel's bulkhead holes had not
been drilled. No holes, no vessel. No vessel, no test.

## Constraints

- **One night.** The team left in the morning.
- **No spare part.** This was the flight vessel. One misplaced hole would scrap it.
- **Both ends had to match**, accurately enough for the bulkhead fasteners to line up.

## Design decisions

The quick option was to mark the holes by hand and drill. I did not: that puts a flight
part's accuracy in a scribe line, twice, once per end.

A jig puts the accuracy in the fixture instead. The pattern is set once and transferred
identically to both ends. Hole positions come from the bolt circle,

$$ \theta_i = \frac{360^{\circ}}{n}\, i, \qquad
   x_i = R\cos\theta_i, \qquad y_i = R\sin\theta_i $$

where $n$ is the number of fasteners and $R$ the bolt circle radius. The jig also stops the
drill wandering on the curved surface, the most likely way to lose position.

Spending part of a short night on a fixture cost time up front and bought accuracy and two
matching ends.

## Outcome

The bulkheads fit on both ends, the vessel was ready by morning, and we ran the hot fire on
schedule.

## What I would do differently

The jig should have existed weeks earlier; the need was knowable. Now I look ahead for
critical-path operations with no tooling yet, because those become overnight problems.
