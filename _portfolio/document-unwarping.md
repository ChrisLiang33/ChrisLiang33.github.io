---
title: Deep Document Unwarping
excerpt: Take a photo of a crumpled page and work out where every pixel belongs on the flat sheet.
collection: portfolio
category: AI
order: 8
thumb: portfolio/document-unwarping.jpg
field: Computer vision, deep learning
when: Fall 2025
where: 'CS 132: Computer Vision, Tufts University'
tech:
- U-Net
- ResNet-34 (pretrained)
- Dense UV prediction
- Differentiable warping
- PyTorch
hero:
  image: document-unwarping/maps.jpg
  alt: Two photos of crumpled pages, each with its true map and the map the network predicted
  caption: Color shows where each pixel belongs on the flat page. The network's maps closely follow the true ones, with blur at the edges.
idea: >-
  A flat page seen at an angle can be fixed with one simple transform. A crumpled page can't, because every spot is bent differently.


  So the network doesn't draw a clean page. **It predicts a map that says where to move each pixel.**
techniques:
- name: Dense UV prediction
  note: Two numbers for every pixel, its position on the flat sheet.
- name: U-Net with a pretrained encoder
  note: A ResNet-34 that already knows edges and textures from ImageNet.
- name: Differentiable warping
  note: Moves the pixels in a way the network can learn through.
- name: Geometry first
  note: Trained on the shape of the page, not its look, plus a smoothness term to keep the map clean.
- name: Classical vision
  note: An earlier project in the class straightened flat pages with contours, corners and a homography.
highlights:
- big: "24M"
  note: parameters
- big: "~2,500"
  note: synthetic photos of crumpled pages on carpet, grass and fabric
- big: "2.5 hours"
  note: of training on one A100 GPU
tools:
- PyTorch
- OpenCV
- ResNet-34
- Mixed-precision training
- NVIDIA A100
---
