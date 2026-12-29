---
title: Auto-Tuning Control Barrier Functions with Reinforcement Learning
card: Auto-Tuning Control Barrier Functions
status: Ongoing
lab: sparc
excerpt: A learned policy that decides, moment by moment, how cautious a robot's safety filter should be.
collection: portfolio
category: Robotics
order: 2
thumb: portfolio/cbf-tuning.jpg
field: Safe control
when: Spring 2026 to present
where: 'SPARC Lab, Tufts University. Started as my final project for CS 141: Probabilistic Robotics.'
skills:
- Control barrier functions
- Reinforcement learning
- Domain randomization
- Obstacle avoidance
- Teacher-student distillation
- Rapid motor adaptation
tech:
- Isaac Lab
- PyTorch
- Unitree Go2
hero:
  side: true
  video: cbf-tuning/weave.mp4
  image: cbf-tuning/poster.jpg
  alt: A simulated four-legged robot walks between pillars to a green goal
  caption: 'Simulation: a Unitree Go2 finds its way between the pillars to the green goal.'
idea: 'A safety filter steps in when a robot is about to crash. Set it too careful and the robot freezes. Set it too loose and it gets too close.


  A person usually picks one setting by hand. Here, **a policy keeps adjusting it while the robot moves.**'
how:
- name: Safety filter
  note: a robust control barrier function changes any command that would lead to a crash.
- name: Policy
  note: sees a small map of the obstacles and picks how careful the filter should be, at every step.
- name: Training
  note: PPO across 4,096 simulated robots, with random friction, pushes and weight shifts.
---
