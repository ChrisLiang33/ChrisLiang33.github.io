---
title: "Probabilistic Trajectory Reconstruction from Keyframes"
excerpt: "Reconstructing high-frequency robot trajectories from sparse keyframes with GPs and a masked VAE."
collection: portfolio
category: "Robotics"
order: 5
thumb: "portfolio/trajectory.jpg"
---

*CS 145: Bayesian Deep Learning, Tufts University. Spring 2026.*

Reconstructing high-frequency robot trajectories from sparse keyframes, with a predicted distribution instead of a single path. Compared per-joint Gaussian Process baselines against a masked variational autoencoder on a real SO-101 manipulator dataset — the VAE wins when keyframes are sparse (below about 1 Hz) by exploiting dataset-wide motion structure; the GP stays competitive at dense rates.

[Download checkpoint report (PDF)](/files/trajectory-reconstruction.pdf)

*With Hyunsu Lee and Larry Qiu.*
