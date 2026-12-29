---
title: Auto-Tuning Control Barrier Functions with Reinforcement Learning
excerpt: A learned policy that decides, moment by moment, how cautious a robot's safety filter should be.
collection: portfolio
category: Robotics
order: 2
thumb: portfolio/cbf-tuning.jpg
field: Reinforcement learning, safe control
when: Spring 2026 to present
where: 'SPARC Lab, Tufts University. Started as my final project for CS 141: Probabilistic Robotics.'
tech:
- Reinforcement learning (PPO)
- Control barrier functions
- Rapid motor adaptation
- Domain randomization
- CNN encoder
hero:
  video: cbf-tuning/weave.mp4
  image: cbf-tuning/poster.jpg
  alt: A simulated four-legged robot walks between pillars to a green goal
  caption: 'Simulation: a Unitree Go2 finds its way between the pillars to the green goal.'
idea: >-
  A safety filter steps in when a robot is about to crash. Set it too careful and the robot freezes. Set it too loose and it gets too close.


  A person usually picks one setting by hand. Here, **a policy keeps adjusting it while the robot moves.**
techniques:
- name: Robust control barrier function
  note: The safety filter. It changes any command that would lead to a crash.
- name: Reinforcement learning (PPO)
  note: Learns which filter settings work best in each moment.
- name: CNN encoder
  note: Turns a small map of nearby obstacles into something the policy can use.
- name: Rapid motor adaptation
  note: Lets the policy adjust to friction and pushes on the fly.
- name: Domain randomization
  note: Random friction, pushes and weight shifts, so it doesn't rely on one perfect world.
highlights:
- big: "4,096"
  note: simulated robots training at once
- big: "Every step"
  note: the filter gets new settings
- big: "Never drives"
  note: the policy only sets how careful the filter is
tools:
- Isaac Lab
- Unitree Go2
---

**More soon.**
