---
title: Multi-Material Pellet Feeder for a 3D Printer
excerpt: A machine that measures out plastic pellets by weight and feeds them to a 3D printer. Within 1 gram, with no scale in the loop.
collection: portfolio
category: Robotics
order: 4
thumb: portfolio/pellet-feeder.jpg
field: Mechatronics, embedded software
when: Summer 2026
where: Nemitz Robotics Group, Tufts University, with Prof. Markus Nemitz
tech:
- Parametric CAD (Python, CadQuery)
- 3D printing
- Stepper motor control
- Arduino (C++)
- Granular simulation (DEM)
- Calibration
---

![Four pellet dispensers side by side, each with a clear bottle on top](/images/pellet-feeder/machine.jpg)
*CAD render: four dispensers, one per material.*

Most 3D printers melt a thin filament. This one melts plastic pellets, which are cheaper and let you mix materials. The hard part is getting the right amount of each material to the printer. I built that part, from the bottles to the printer's intake.

## How it works

<img class="figure-small" src="/images/pellet-feeder/exploded.jpg" alt="One dispenser taken apart: bottle, holder, tube, orange screw and end cap">
*One dispenser, taken apart. Turning the orange screw pushes pellets out.*

1. Pellets fall from a bottle into a tube.
2. A motor turns a screw, and each turn pushes out a known weight.
3. Hoses carry the pellets to a merge piece and into the printer.

You type an amount in grams, and the software turns it into motor steps. It slows down for the last 0.8 g so it stops cleanly.

## Results

- **Accuracy:** within 1 g, and typically within 0.4 g on a 6 g dose
- **Iteration:** about 65 CAD revisions, with automatic checks for blocked paths and colliding parts
- **Jamming:** I simulated pellets falling through the printer's narrow intake before relying on it

![Chart: smooth pellets pass the narrow intake quickly, rough pellets stall](/images/pellet-feeder/dem.jpg)
*Simulated pellets through the intake. Smooth pellets (green) flow. Rough ones (red) can jam, which is why the machine feeds a little at a time.*

*The feeder tube starts from the lab's own design, and it feeds the lab's extruder.*
