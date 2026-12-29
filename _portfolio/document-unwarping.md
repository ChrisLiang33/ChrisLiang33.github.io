---
title: Deep Document Unwarping
card: Deep Document Unwarping
excerpt: Take a photo of a crumpled page and work out where every pixel belongs on the flat sheet.
collection: portfolio
category: AI
order: 8
thumb: portfolio/document-unwarping.jpg
field: Computer vision
when: Fall 2025
where: 'CS 132: Computer Vision, Tufts University'
skills:
- Deep learning
- Dense prediction
- Synthetic data
- Transfer learning
tech:
- PyTorch
- OpenCV
- U-Net
- ResNet-34
hero:
  image: document-unwarping/maps.jpg
  alt: Two photos of crumpled pages, each with its true map and the map the network predicted
  caption: Color shows where each pixel belongs on the flat page. The network's maps closely follow the true ones, with blur at the edges.
idea: 'A flat page seen at an angle can be fixed with one simple transform. A crumpled page can''t, because every spot is bent differently.


  So the network doesn''t draw a clean page. **It predicts a map that says where to move each pixel.**'
how:
- name: Network
  note: a U-Net with a pretrained ResNet-34 encoder predicts two numbers for every pixel, its spot on the flat page.
- name: Training
  note: on the shape of the page, not its look, with about 2,500 synthetic photos of crumpled pages.
---
