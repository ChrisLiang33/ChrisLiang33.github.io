---
title: Auto-Tuning Control Barrier Functions with Reinforcement Learning
excerpt: A learned policy that decides, moment by moment, how cautious a robot's safety filter should be. Ongoing work.
collection: portfolio
category: Robotics
order: 2
thumb: portfolio/cbf-tuning.jpg
field: Reinforcement learning, safe control
when: Spring 2026 to present
where: 'SPARC Lab, Tufts University. The first version was my final project for CS 141: Probabilistic Robotics.'
tech:
- Reinforcement learning (PPO)
- Control barrier functions
- Rapid motor adaptation
- Domain randomization
- CNN encoder
- Isaac Lab
- Unitree Go2
---

<video class="project-video" autoplay loop muted playsinline controls preload="metadata" poster="/images/cbf-tuning/poster.jpg" aria-label="A simulated four-legged robot walks between pillars to a green goal">
  <source src="/images/cbf-tuning/weave.mp4" type="video/mp4">
</video>
*Simulation: a Unitree Go2 finds its way between the pillars to the green goal.*

A safety filter sits between a robot and its planner and changes any command that would cause a crash. Its settings decide how cautious it is. Set them for the worst case and the robot crawls or freezes. Set them loose and it gets too close. Usually a person tunes them by hand, once, for one place.

Here a policy trained with reinforcement learning tunes them while the robot moves.

- **What it sees:** a small map of the obstacles, plus the robot's own motion, friction and pushes
- **What it decides:** the settings of a robust control barrier function, at every step
- **How it trains:** PPO across 4,096 simulated robots at once, with random friction, pushes and weight shifts

The policy never drives the robot. It only sets how careful the filter is.

**Ongoing, more soon.**
