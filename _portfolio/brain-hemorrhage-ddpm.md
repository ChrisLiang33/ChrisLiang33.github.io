---
title: Brain Hemorrhage Detection with DDPM Reconstruction
card: Brain Hemorrhage Detection
excerpt: Teach a model what a healthy brain looks like, then let it point at whatever doesn't fit.
collection: portfolio
category: AI
order: 9
thumb: portfolio/brain.jpg
field: Generative AI
when: Fall 2025
where: 'CS 150: Generative AI, Tufts University, with Prof. Li-Ping Liu'
team: Dennis Loevlie and Roger Brockett
skills:
- Diffusion models
- Anomaly detection
- Medical imaging
- Unsupervised learning
tech:
- PyTorch
- U-Net
hero:
  image: brain/example.jpg
  alt: A CT scan with a bleed, the model's rebuilt version, the largest errors, and the errors drawn on the scan
  caption: Where the rebuilt scan is most wrong is where to look.
idea: Train a diffusion model only on healthy brain scans, then ask it to rebuild new ones. It has never seen a bleed, so that is the part it should get wrong. **Its mistakes become the detector.**
how:
- name: Rebuild
  note: cover one patch of the scan with noise and let the model fill it back in.
- name: Compare
  note: subtract the rebuilt scan from the real one. Big differences mean "look here."
links:
- label: See the full poster (PDF)
  url: /files/brain-hemorrhage-ddpm.pdf
---
