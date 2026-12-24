---
title: Deep Document Unwarping
excerpt: A neural network that looks at a photo of a crumpled page and works out where every pixel belongs on the flat sheet.
collection: portfolio
category: AI
order: 8
thumb: portfolio/document-unwarping.jpg
field: Computer vision, deep learning
when: Fall 2025
where: 'CS 132: Computer Vision, Tufts University'
tech:
- PyTorch
- U-Net
- ResNet-34 (pretrained)
- Dense UV prediction
- Differentiable warping
- Mixed-precision training
- OpenCV
---

![Two photos of crumpled pages, each with its true map and the map the network predicted](/images/document-unwarping/maps.jpg)
*Color shows where each pixel belongs on the flat page. The network's maps closely follow the true ones, with blur at the edges.*

A flat page seen at an angle can be fixed with one simple transform. A crumpled page can't, because every spot is bent differently. So the network predicts a full map, one position for each pixel.

- **Model:** a U-Net with a ResNet-34 encoder pretrained on ImageNet, 24 million parameters
- **Data:** about 2,500 synthetic photos of crumpled pages on carpet, grass and fabric
- **Training:** 50 epochs at 512 × 512 pixels, about 2.5 hours on one A100 GPU

**What I learned:** the first version tried to match the look of the clean page, and it failed. Moving pixels around can never turn grass into white paper. Teaching the network the geometry directly fixed it.

An earlier project in the same class straightened flat pages with classical vision: thresholding, contours, corner detection and a homography.
