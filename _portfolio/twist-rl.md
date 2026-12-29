---
title: 'Twist-RL: Extending Force-Based Learning to Helical Manipulation'
card: 'Twist-RL: Learning to Unscrew a Cap'
excerpt: A robot arm that learns to unscrew a cap by learning the twist, not the arm motion.
collection: portfolio
category: Robotics
order: 6
thumb: portfolio/twist-rl.jpg
field: Manipulation
when: Fall 2025
where: 'CS 138: Reinforcement Learning, Tufts University'
team: Xintong Yu and Tomas Maranga
skills:
- Reinforcement learning
- Contact-rich manipulation
- Reward design
- Force-based learning
tech:
- MuJoCo
- robosuite
- PyTorch
- Franka Panda arm
hero:
  side: true
  video: twist-rl/unscrew.mp4
  image: twist-rl/poster.jpg
  alt: A simulated Franka robot arm unscrews a red cap from a blue bottle
  caption: The trained policy unscrewing a cap on a simulated Franka Panda arm.
idea: 'Earlier work called FLEX taught robots to open drawers and doors by learning forces instead of joint motions. We took the idea to screws.


  **Learn the twist the cap needs first, with no robot at all.** Then hand that skill to a robot arm.'
how:
- name: Policy
  note: outputs one number, the torque on the cap. It learns with TD3.
- name: Screw joint
  note: MuJoCo doesn't have one, so we tied a hinge to a slide. Turn it and it rises.
- name: Reward
  note: points for turning, a cost for wasted torque, and a bonus when the cap comes off.
links:
- label: Read the report (PDF)
  url: /files/twist-rl-report.pdf
- label: See the slides (PDF)
  url: /files/twist-rl-slides.pdf
---
