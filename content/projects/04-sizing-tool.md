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
  Automated fluid system sizing so the team can compare designs in seconds instead of hours
  of hand calculation.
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

In a feed system every change ripples. A new tube size moves velocity, Reynolds number,
friction, and pressure drop, which moves the required tank pressure, regulator setpoint, and
tank structure. By hand that takes long enough that teams stop exploring and take the first
answer that works. I wanted "what if this line were larger?" to get an instant answer.

## What it computes

Given propellant properties, target mass flow, and line and tank geometry, it returns total
pressure drop, flow rates, and sizing.

Velocity and flow regime:

$$ v = \frac{4Q}{\pi D^{2}}, \qquad Re = \frac{\rho v D}{\mu} $$

Friction factor from Swamee-Jain, which avoids iterating Colebrook:

$$ f = \frac{0.25}{\left[\log_{10}\!\left(\dfrac{\varepsilon}{3.7 D} + \dfrac{5.74}{Re^{0.9}}\right)\right]^{2}} $$

Major and minor losses:

$$ \Delta p_{\text{major}} = f \, \frac{L}{D} \, \frac{\rho v^{2}}{2}, \qquad
   \Delta p_{\text{minor}} = K \, \frac{\rho v^{2}}{2} $$

Summed, they set the tank pressure needed at the injector:

$$ p_{\text{tank}} = p_{\text{injector}} + \sum \Delta p $$

## A verification tool for the poppet valves

I also built a calculator for the teammates designing our pneumatic poppet valves. It runs
the three checks that decide whether a valve holds pressure and actuates: body hoop stress,
poppet force balance, and thread shear. Valve geometry can be checked in seconds, and everyone
checks against the same math.

## Why it mattered

Line sizing became a trade study instead of a guess. It also made the
[Project Clementine](clementine.html) diagnosis immediate: when the GN2 pressure drop came in
high, the model showed what it *should* have been, pointing straight at undersized tubing.

## What I would do differently

Add compressible flow from the start. Incompressible relations suit the liquid lines, but the
high-pressure GN2 side needs compressibility and choked-flow limits,

$$ \frac{p^{*}}{p_{0}} = \left(\frac{2}{\gamma+1}\right)^{\frac{\gamma}{\gamma-1}} \approx 0.528 \quad (\gamma = 1.4) $$

so the pressurant side gets the same rigor as the propellant side.
