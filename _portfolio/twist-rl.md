---
title: 'Twist-RL: Extending Force-Based Learning to Helical Manipulation'
excerpt: A reinforcement learning policy that learns to unscrew a cap by feeling for the right torque, then runs on a simulated robot arm.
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
- Actor-critic
- Force-space control
- Reward design
- PyTorch
- MuJoCo
- Robosuite
- Franka Panda
---

<video class="project-video" autoplay loop muted playsinline controls preload="metadata" poster="/images/twist-rl/poster.jpg" aria-label="A simulated Franka robot arm unscrews a red cap from a blue bottle">
  <source src="/images/twist-rl/unscrew.mp4" type="video/mp4">
</video>
*The trained policy unscrewing a cap on a simulated Franka Panda arm.*

Earlier work called FLEX taught robots to open drawers and doors by learning forces instead of joint motions. We extended the idea to screws.

- **The trick:** the policy trains on the object alone, with no robot in the loop. It learns the torque the cap needs, and a robot arm then applies it.
- **The joint:** MuJoCo has no screw joint, so we built one by tying a hinge to a slide.
- **The reward:** progress in turning, minus a cost for wasted torque, plus a bonus when the cap comes off

Training settled after about 200 episodes. The value estimates kept climbing after the reward had flattened, a sign that TD3 may have been overestimating, so exploration and reward design are what I would work on next.

[Read the report (PDF)](/files/twist-rl-report.pdf) · [See the slides (PDF)](/files/twist-rl-slides.pdf)
