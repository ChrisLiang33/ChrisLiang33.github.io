---
title: 'Twist-RL: Extending Force-Based Learning to Helical Manipulation'
excerpt: A robot arm that learns to unscrew a cap by learning the twist, not the arm motion.
collection: portfolio
category: Robotics
order: 6
thumb: portfolio/twist-rl.jpg
field: Reinforcement learning, manipulation
when: Fall 2025
where: 'CS 138: Reinforcement Learning, Tufts University'
team: Xintong Yu and Tomas Maranga
tech:
- Reinforcement learning (TD3)
- Force-space control
- Reward design
- MuJoCo
- Franka Panda
hero:
  side: true
  video: twist-rl/unscrew.mp4
  image: twist-rl/poster.jpg
  alt: A simulated Franka robot arm unscrews a red cap from a blue bottle
  caption: The trained policy unscrewing a cap on a simulated Franka Panda arm.
idea: >-
  Earlier work called FLEX taught robots to open drawers and doors by learning forces instead of joint motions. We took the idea to screws.


  **Learn the twist the cap needs first, with no robot at all.** Then hand that skill to a robot arm.
techniques:
- name: TD3
  note: An actor picks the torque, and two critics judge it.
- name: Force-space learning
  note: The policy trains on the cap alone, so it isn't tied to one robot.
- name: A homemade screw joint
  note: MuJoCo doesn't have one, so we tied a hinge to a slide. Turn it and it rises.
- name: Reward design
  note: Points for turning, a cost for wasted torque, and a bonus when the cap comes off.
highlights:
- big: "1 number"
  note: is all the policy outputs, the torque on the cap
- big: "0 robots"
  note: needed during training
- big: "~200"
  note: practice episodes until the reward settled
tools:
- PyTorch
- MuJoCo
- Robosuite
- Franka Panda
links:
- label: Read the report (PDF)
  url: /files/twist-rl-report.pdf
- label: See the slides (PDF)
  url: /files/twist-rl-slides.pdf
---
