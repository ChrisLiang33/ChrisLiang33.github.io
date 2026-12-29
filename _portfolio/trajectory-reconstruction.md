---
title: Probabilistic Trajectory Reconstruction from Keyframes
excerpt: Filling in a robot arm's full motion from a few snapshots, and saying how sure we are.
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
hero:
  image: trajectory/error.jpg
  alt: 'Chart: the VAE has lower error with few keyframes, the Gaussian process with many'
  caption: Lower is better. The neural network wins with few snapshots, the simple curve wins with many. Validation error on 33 recordings.
idea: >-
  Robots record their motion many times a second, and that data gets heavy. What if you kept a few snapshots and rebuilt the rest?


  There is more than one way to get between two snapshots. **So we predict a range of likely motions, not just one path.**
techniques:
- name: Gaussian process
  note: Draws a smooth curve through the snapshots, one joint at a time. We wrote it without a GP library.
- name: Masked variational autoencoder
  note: A neural network that sees a motion with most of it hidden and learns to fill in the gaps.
- name: Kernel search
  note: Tried four kinds of smoothness to see which fits a real arm.
- name: Checking the confidence
  note: Counted how often the true motion fell inside the predicted range. The network was too sure of itself.
highlights:
- big: "166"
  note: real recordings of an arm picking up a block
- big: "5 joints"
  note: to rebuild for every motion
- big: "2 methods"
  note: one classic, one deep, on the same data
tools:
- PyTorch
- SO-101 robot arm
- Matplotlib
links:
- label: Read the checkpoint report (PDF)
  url: /files/trajectory-reconstruction.pdf
---
