---
title: 'Jumbot-B: 3D-Printed Bipedal Robot'
excerpt: A two-legged robot we designed, printed, wired and taught to walk from nothing.
collection: portfolio
category: Robotics
order: 3
thumb: portfolio/jumbot.jpg
field: Hardware, legged robots
when: Spring 2026
where: 'ME 134: Robotics Studio, Tufts University, with Prof. Markus Nemitz'
team: Zhenkai Gao
tech:
- CAD
- 3D printing
- Gait design
- Raspberry Pi 4
- Serial bus servos
hero:
  image: jumbot/hero.jpg
  alt: Render of Jumbot-B walking
  caption: Render from our CAD model.
idea: >-
  Build a walking robot end to end, then teach it to walk by hand. We posed it through one step like a puppet, recorded every joint angle, and played the motion back on repeat.


  **No simulation. All the tuning happened on the real robot.**
techniques:
- name: CAD and 3D printing
  note: One leg first, then the full robot. Parts that broke got redesigned and reprinted.
- name: Four-bar knee linkage
  note: The knee servo drives the lower leg through a linkage.
- name: Pose-and-replay gait
  note: Servo encoders record the poses, and a repeating function turns them into a walk.
- name: Joint limits in software
  note: Every command is kept inside a range we tested by hand, so a bad one can't break the leg.
highlights:
- big: "4.0 cm/s"
  note: best walking speed, 3.1x its first reliable gait
- big: "8 servos"
  note: four joints in each leg
- big: "5.4 W"
  note: peak power
- big: "374 mm"
  note: tall
tools:
- Onshape
- Prusa 3D printers
- Raspberry Pi 4
- LX-16A bus servos
- IMU
- Python
links:
- label: See the full build
  url: /jumbot/
---

<video class="project-video" autoplay loop muted playsinline controls preload="metadata" poster="/images/jumbot/real-robot-poster.jpg" aria-label="The real green and white Jumbot-B robot shifting its weight on the lab floor">
  <source src="/images/jumbot/real-robot.mp4" type="video/mp4">
</video>

<p class="project-caption">The real robot shifting its weight on the lab floor, April 2026.</p>
