---
title: Probabilistic Trajectory Reconstruction from Keyframes
card: Trajectory Reconstruction from Keyframes
excerpt: Filling in a robot arm's full motion from a few snapshots, and saying how sure we are.
collection: portfolio
category: Robotics
order: 7
thumb: portfolio/trajectory.jpg
field: Probabilistic ML
when: Spring 2026
where: 'CS 145: Bayesian Deep Learning, Tufts University'
team: Hyunsu Lee and Larry Qiu
skills:
- Gaussian processes
- Variational autoencoders
- Uncertainty estimation
- Generative modeling
- Teleoperation data
tech:
- PyTorch
- NumPy
- SO-101 robot arm
hero:
  side: true
  image: trajectory/paths.jpg
  alt: Twenty colored paths drawn in 3D, most of them arcs between two spots
  caption: Paths of the arm's hand in 20 of the real recordings. Most arc over from one side to the other.
idea: 'Robots record their motion many times a second, and that data gets heavy. What if you kept a few snapshots and rebuilt the rest?


  There is more than one way to get between two snapshots. **So we predict a range of likely motions, not just one path.**'
how:
- name: Gaussian process
  note: draws a smooth curve through the snapshots, one joint at a time.
- name: Masked variational autoencoder
  note: a neural network that learns to fill in the hidden parts of a motion.
- name: Data
  note: 166 real recordings of an arm picking up a block.
links:
- label: Read the checkpoint report (PDF)
  url: /files/trajectory-reconstruction.pdf
---
