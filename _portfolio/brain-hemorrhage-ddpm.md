---
title: Brain Hemorrhage Detection with DDPM Reconstruction
excerpt: A diffusion model that has only seen healthy brains, used to spot the ones that aren't.
collection: portfolio
category: AI
order: 9
thumb: portfolio/brain.jpg
field: Generative AI, medical imaging
when: Fall 2025
where: 'CS 150: Generative AI, Tufts University, with Prof. Li-Ping Liu'
team: Dennis Loevlie and Roger Brockett
tech:
- Diffusion models (DDPM)
- U-Net
- Anomaly detection
- PyTorch
- Hugging Face Diffusers
- CT imaging
---

![A CT scan with a bleed, the model's rebuilt version, the largest errors, and the errors drawn on the scan](/images/brain/example.jpg)
*The model rebuilds the scan. Where it gets it most wrong is where to look.*

Labeled medical scans are hard to get. So we trained a diffusion model on healthy images only and asked it to rebuild new ones. If it struggles to rebuild a spot, that spot is probably not healthy.

- **Test on digits:** 0.93 AUROC at finding digits we had damaged on purpose
- **Real brain CT:** 0.72 AUROC with a 30-million-parameter model trained from scratch

**What surprised us:** a pretrained model almost four times larger rebuilt the scans better but found bleeds worse, at 0.68. A likely reason: a model that can rebuild anything also rebuilds the bleed.

[See the poster (PDF)](/files/brain-hemorrhage-ddpm.pdf)
