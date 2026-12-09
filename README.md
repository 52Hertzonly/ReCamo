# ReCamo: Intra-Image State Memory Replay for Camouflaged Object Detection

Official repository for **ReCamo: Intra-Image State Memory Replay for Camouflaged Object Detection**.

![Task](https://img.shields.io/badge/Task-Camouflaged%20Object%20Detection-blue)
![Framework](https://img.shields.io/badge/Framework-PyTorch-red)
![Backbone](https://img.shields.io/badge/Backbone-SAM2-green)
![Status](https://img.shields.io/badge/Code-Coming%20Soon-orange)

## Introduction

ReCamo is an intra-image state memory replay framework that adapts SAM2 to single-image camouflaged object detection (COD).

Unlike conventional memory mechanisms that rely on temporal observations or external memory banks, ReCamo constructs structured camouflage-state memory directly from the current image and selectively replays image-specific evidence to refine visual representations and segmentation predictions.

The proposed framework consists of three main components:

- **Structured Camouflage-State Memory (SCSM):** Constructs five complementary memory states to preserve heterogeneous camouflage evidence.
- **Camouflage-State Replay Adapter (CSRA):** Models supportive and competitive relationships among memory states for selective feature adaptation.
- **Conflict-Guided Anchor Correction (CGAC):** Selectively corrects inconsistent predictions through conflict-guided bounded residual correction.

## Framework

<!-- The overview figure will be added here. -->

## Prediction Maps

Prediction maps for the following four COD benchmarks will be made available in this repository.

| Dataset | Prediction Maps |
| :--- | :---: |
| CAMO | Coming soon |
| CHAMELEON | Coming soon |
| COD10K | Coming soon |
| NC4K | Coming soon |

## Code Release

The source code, pretrained model weights, and detailed instructions for training and inference will be publicly released upon acceptance of the paper.

## Acknowledgements

Our implementation is built upon [SAM 2](https://github.com/facebookresearch/sam2). We sincerely thank the authors for their outstanding work and publicly available resources.

## Contact

For questions or suggestions, please feel free to contact us:

- fazhanyang@cumt.edu.cn
