---
title: 'Jumbot-B: 3D-Printed Bipedal Robot'
excerpt: 'A 3D-printed walking robot built end to end: CAD, fabrication, electronics and gait tuning. 4.0 cm/s after a 3.1x speedup, at 5.4 W peak power.'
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
- Raspberry Pi 4
- Serial bus servos
- IMU
- Gait design
- Python
---

![Render of Jumbot-B walking](/images/jumbot/hero.jpg)
*Render from the CAD model.*

We designed, printed, wired and programmed a two-legged robot from nothing. Each leg has four joints, driven by eight bus servos and a Raspberry Pi 4. It walks with periodic gaits tuned by hand on the real robot, from servo encoder readings.

- **Speed:** 4.0 cm/s, a 3.1x speedup over its first reliable gait
- **Power:** 5.4 W at peak
- **Cost of transport:** about 2.0
- **Size:** 374 mm tall, with quick-swap legs

<video class="project-video" autoplay loop muted playsinline controls preload="metadata" poster="/images/jumbot/real-robot-poster.jpg" aria-label="The real green and white Jumbot-B robot shifting its weight on the lab floor">
  <source src="/images/jumbot/real-robot.mp4" type="video/mp4">
</video>
*The real robot shifting its weight on the lab floor, April 2026.*

[**See the full project page →**](/jumbot/)
