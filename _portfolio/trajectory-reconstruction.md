---
title: Probabilistic Trajectory Reconstruction from Keyframes
excerpt: Filling in a robot arm's full motion from a few snapshots, with a measure of how sure the model is.
collection: portfolio
category: Robotics
order: 7
thumb: portfolio/trajectory.jpg
field: Probabilistic machine learning, manipulation
when: Spring 2026
where: 'CS 145: Bayesian Deep Learning, Tufts University'
team: Hyunsu Lee and Larry Qiu
tech:
- Variational autoencoder
- Gaussian processes
- Bayesian inference
- Uncertainty estimation
- PyTorch
- SO-101 robot arm
---

Robots record their motion many times per second, and that data gets heavy. What if you kept only a few snapshots and rebuilt the rest?

We compared two ways to do it on 166 real recordings of an SO-101 arm picking up a block. Both predict a range of likely motions, not just one path.

- **Gaussian process:** a smooth curve through the snapshots, one joint at a time
- **Masked variational autoencoder:** a neural network that learns what this task's motions usually look like

![Chart: the VAE has lower error with few keyframes, the Gaussian process with many](/images/trajectory/error.jpg)
*Lower is better. Validation error on 33 recordings, from our project checkpoint.*

**What we found:** with fewer than about one snapshot per second, the neural network wins, because it knows the task. With more snapshots, the simple curve wins by a lot. The network was also too sure of itself, so its confidence needs work.

[Read the checkpoint report (PDF)](/files/trajectory-reconstruction.pdf)
