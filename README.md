[README.md](https://github.com/user-attachments/files/35794100/README.md)
<div align="center">

<img src="assets/banner.png" alt="A2O: Asset-to-Occupancy for Vision-Only Semantic 3D Occupancy Auto-Labeling" width="100%">

Konyul Park<sup>\*</sup>,
Daehun Kim<sup>\*</sup>,
Joonwon Choi,
Jun Won Choi<sup>†</sup>

**Seoul National University, Republic of Korea**

<sup>\*</sup> Equal contribution &nbsp;&nbsp; <sup>†</sup> Corresponding author

[![Project Page](https://img.shields.io/badge/Project-Page-19E9F3)](https://daehunkim1029.github.io/A2O-Page/)
[![arXiv](https://img.shields.io/badge/arXiv-Coming%20Soon-b31b1b)](#citation)
[![Code](https://img.shields.io/badge/Code-Coming%20Soon-6B7782)](#getting-started)

</div>

<p align="center">
  <img src="assets/teaser.png" alt="The same intersection labeled four ways: ground truth, a rendering-based self-supervised method with blurry objects, a depth-lifting auto-labeling method with incomplete objects, and A2O with complete objects and a denoised ground." width="100%">
</p>

## Overview

**A2O** labels 3D semantic occupancy from cameras alone. Existing camera-only labels are built from the
surfaces the cameras observed, so vehicles come out blurry or incomplete. A2O borrows **complete object shapes
from an image-to-3D model** and places them in the scene **coarse to fine**, using the partial observation as
an anchor for the shape, not as its definition.

| Label quality | Downstream model | Hidden regions | Setting |
| :---: | :---: | :---: | :---: |
| **26.56 mIoU** | **26.61 mIoU** | **18.79 mIoU** | **Cameras only** |
| +5.64 over the previous best camera-only labels (AutoOcc-V) | +3.74 over the same model trained on ShelfOcc labels | +6.07 over partial points, in voxels the cameras did not see | No LiDAR, no 3D boxes, no detector trained on 3D labels |

All numbers are on Occ3D-nuScenes (0.4 m voxels, ±40 m range).

## Method

<p align="center">
  <img src="assets/overview.gif" alt="Concept animation of the four A2O stages on a synthetic street scene." width="80%">
</p>

<p align="center">
  <img src="assets/pipeline.png" alt="A2O pipeline: (a) 3D Gaussian and asset initialization, (b) surface-anchored asset alignment, (c) asset-level Gaussian optimization, (d) structure-aware occupancy splatting." width="100%">
</p>

| Stage | What it does |
|---|---|
| **Asset generation** | Depth and instance masks lift each frame into semantic 3D points. A pretrained image-to-3D model (SAM 3D) turns every dynamic instance into a complete Gaussian asset. |
| **SA³** · Surface-Anchored Asset Alignment | Scale comes from the observed height. Pose comes from anchoring a camera-facing corner of the asset to the observed surface, so the unseen volume lands behind it. |
| **ALGO** · Asset-Level Gaussian Optimization | Each asset moves as one rigid body. Rendering losses refine only its yaw and horizontal position, and a temporal term keeps one object at one size across frames. |
| **SOS** · Structure-aware Occupancy Splatting | Assets and the static scene are voxelized separately. Objects win where the two overlap, and the ground is kept as a thin surface. |

The animation is a concept illustration on a synthetic scene, not an experimental result.

## Results

<p align="center">
  <img src="assets/results.png" alt="Bar charts: label quality mIoU 26.56 for A2O against 20.92 for AutoOcc-V; downstream model mIoU 26.61 for A2O labels against 22.87 for ShelfOcc labels; hidden-region mIoU 18.79 against 12.72." width="100%">
</p>

### Label quality

Generated labels against the Occ3D-nuScenes ground truth. Online self-supervised methods are evaluated by
their predictions; AutoOcc-V and A2O by their offline labels.

| Method | RayIoU | mIoU | bus | car | truck | driv. surf. | sidewalk | terrain |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| LangOcc | n/a | 12.04 | 5.78 | 13.92 | 11.02 | 42.10 | 12.44 | 27.17 |
| GaussianOcc | 13.43 | 12.59 | 13.94 | 16.75 | 10.32 | 41.28 | 19.32 | 18.26 |
| PG-Occ | 13.92 | 15.15 | 23.63 | 26.42 | 17.29 | 37.81 | 19.29 | 20.85 |
| GaussianFlowOcc | 16.47 | 17.08 | 18.98 | 17.15 | 12.33 | 61.03 | 31.17 | 34.78 |
| AutoOcc-V | n/a | 20.92 | 7.81 | 20.42 | 12.88 | 55.54 | 24.23 | 27.14 |
| **A2O (ours)** | **24.12** | **26.56** | **30.71** | **33.64** | **19.13** | **76.32** | **40.66** | **50.18** |

### Downstream model

Occupancy prediction on Occ3D-nuScenes. Both auto-label sets train the same STCOcc model.

| Method | IoU | mIoU |
|---|:---:|:---:|
| SelfOcc | 44.05 | 10.54 |
| OccNeRF | 46.43 | 10.81 |
| GaussianOcc | 42.91 | 11.26 |
| GaussTR | 44.54 | 13.26 |
| EasyOcc | 38.86 | 15.96 |
| GaussianFlowOcc | 46.91 | 17.08 |
| ShelfOcc + STCOcc | 56.14 | 22.87 |
| **A2O (ours) + STCOcc** | **61.76** | **26.61** |

The "others" and "other flat" classes are excluded from mIoU. Per-class numbers for both tables are on the
[project page](https://daehunkim1029.github.io/A2O-Page/).

## Qualitative results

<p align="center">
  <img src="assets/flythrough.gif" alt="Fly-through of an Occ3D-nuScenes scene: ground truth, GaussianFlowOcc with a vehicle smeared into a long streak, and A2O with one compact, complete car." width="100%">
</p>

Same scene, same camera path: ground truth, GaussianFlowOcc and A2O. More scenes and close-ups of distant
and occluded vehicles are on the [project page](https://daehunkim1029.github.io/A2O-Page/).

## Getting started

The code is being prepared for release. Planned:

- [ ] A2O label generation pipeline
- [ ] A2O labels for Occ3D-nuScenes
- [ ] Training configs and checkpoints for the downstream model

## Citation

```bibtex
@article{park2026a2o,
  title   = {A2O: Asset-to-Occupancy for Vision-Only Semantic 3D Occupancy Auto-Labeling},
  author  = {Park, Konyul and Kim, Daehun and Choi, Joonwon and Choi, Jun Won},
  journal = {arXiv preprint},
  year    = {2026}
}
```

## Acknowledgements

A2O builds on:

- [UniDepth](https://github.com/lpiccinelli-eth/UniDepth) for metric depth
- [Grounded SAM](https://github.com/IDEA-Research/Grounded-Segment-Anything) for open-vocabulary instance masks
- SAM 3D for image-to-3D assets
- [3D Gaussian Splatting](https://github.com/graphdeco-inria/gaussian-splatting)
- [AB3DMOT](https://github.com/xinshuoweng/AB3DMOT) for tracking
- STCOcc as the downstream occupancy model
- [Occ3D](https://github.com/Tsinghua-MARS-Lab/Occ3D) and [nuScenes](https://www.nuscenes.org/) for data and evaluation

Camera images in this repository are from nuScenes and are subject to the
[nuScenes terms of use](https://www.nuscenes.org/terms-of-use).
