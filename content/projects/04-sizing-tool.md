---
slug: sizing-tool
title: Fluid System Sizing & Trade Study Tool
subtitle: Python / MATLAB design automation
tag: SW-01
role: Author
org: Highlander Space Program, UC Riverside
period: 2025 - Present
status: active
order: 4
featured: true
did: Automated fluid system sizing in Python and MATLAB
outcome: Trade studies in seconds, not hours
summary: >
  A Python/MATLAB tool that sizes fluid systems in seconds instead of hours.
skills:
  - Python
  - MATLAB
  - Fluid mechanics
  - Trade studies
  - Design automation
hero: sizing-tool/hero.jpg
hero_caption: Tool output for tank and line sizing with pressure-drop calculations.
images:
  - file: sizing-tool/poppet-verification.jpg
    caption: "The poppet-valve verification tool I built for the team: hoop stress, force balance, and thread shear."
---

## The problem

Change one tube size and pressure drop, tank pressure, regulator setpoint, and tank
structure all move. By hand that is slow, so teams stop comparing options. I wanted
"what if this line were bigger?" answered instantly.

## What it does

Inputs: propellant, mass flow, line and tank geometry. Outputs: pressure drop, flow
rates, and sizing. It chains continuity, Reynolds number, Swamee-Jain friction (no
Colebrook iteration), and major and minor losses into the tank pressure required:

$$ p_{\text{tank}} = p_{\text{injector}} + \sum \Delta p $$

## Poppet valve checker

A second tool for teammates designing our pneumatic poppet valves: body hoop stress,
poppet force balance, and thread shear. Seconds per check, and one shared set of math.

## Impact

Line sizing became a trade study, not a guess. When Clementine's GN2 pressure drop came
in high, the model pointed straight at undersized tubing.

## What I would do differently

Model compressible and choked flow on the GN2 side from day one.
