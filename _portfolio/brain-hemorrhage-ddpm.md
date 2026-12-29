---
title: Brain Hemorrhage Detection with DDPM Reconstruction
excerpt: Teach a model what a healthy brain looks like, then let it point at whatever doesn't fit.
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
- CT imaging
hero:
  image: brain/example.jpg
  alt: A CT scan with a bleed, the model's rebuilt version, the largest errors, and the errors drawn on the scan
  caption: Where the rebuilt scan is most wrong is where to look.
idea: >-
  Labeled scans of brain bleeds are hard to get. Healthy ones are easier. So we train a diffusion model only on healthy images and ask it to rebuild new scans.


  It has never seen a bleed, so that is the part it should get wrong. **Its mistakes become the detector.**
steps_title: How it learns
steps:
- image: brain/step-healthy.jpg
  alt: A CT slice with a green box around one patch
  text: Pick a patch of a scan
- image: brain/step-noised.jpg
  alt: The same slice with the patch covered in noise
  text: Cover it with noise
- image: brain/step-rebuilt.jpg
  alt: The same slice with the patch rebuilt by the model
  text: Rebuild it from what's around it
techniques:
- name: Diffusion model (DDPM)
  note: Learns to turn noise back into a healthy image.
- name: Patch-wise noising
  note: Only one square is hidden at a time, so the rest of the brain guides the repair.
- name: Reconstruction error
  note: Subtract the rebuilt scan from the real one. Big differences mean "look here."
- name: A test we could grade
  note: We painted random blobs on handwritten digits first, so we knew exactly where the damage was.
- name: Scratch vs. pretrained
  note: We trained our own U-Net and compared it with a much larger one that Google had pretrained on faces.
highlights:
- big: "0 bleeds"
  note: shown to the model in training
- big: "0.93 AUROC"
  note: finding damaged digits
- big: "0.72 AUROC"
  note: finding bleeds on real CT scans
- big: "Small won"
  note: our 30M model beat a pretrained 114M one at finding bleeds
tools:
- PyTorch
- Hugging Face Diffusers
- U-Net
- AdamW
- MNIST
- Brain CT scans
---

<a class="project-poster" href="/files/brain-hemorrhage-ddpm.pdf"><img src="/images/brain/poster.jpg" alt="The project poster"><span><strong>See the full poster</strong>The method, the digit experiments and the training curves on one page. Opens as a PDF.</span></a>
