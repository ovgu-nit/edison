---
title: "ODE-3D: A Dataset for Multimodal Attention-Based Object Detection in Human–Machine Interaction"
description: A multimodal reference dataset and BLSTM fusion model that determine which object a person refers to by combining gaze direction, head pose and pointing gesture, including objects outside the robot camera's field of view.
background: /assets/theme/images/title-img.png
image: /assets/theme/images/publications/ode-3d.jpg
author: "Christian Becker, Magnus Jung, Thorsten Hempel, Ayoub Al-Hamadi"
categories: [Publication]
doi: "10.1038/s41598-026-84225-4"
conference: "**Scientific Reports 2026**, 16(1), 43056 &middot; Springer Nature &middot; [doi.org/10.1038/s41598-026-84225-4](https://doi.org/10.1038/s41598-026-84225-4)"
tags: [publication, dataset, human-robot interaction, gaze estimation, head pose estimation, pointing gestures, multimodal fusion]
---

## Abstract

In cooperative working environments, human-machine interaction has the potential to support human activities and increase their efficiency. Intuitive design of this interaction is necessary to ensure high user-friendliness and acceptance. This requires the machine to be able to reliably detect and correctly interpret human communication signals. Based on these signals, objects in the environment that humans are focusing on can be identified. This work investigates the attention-based determination of target objects, taking into account the modalities of gaze direction, head pose, and pointing gestures.

For this purpose, a novel dataset is designed and recorded to serve as a reference for target object determination. The Object Detection Environment 3D (ODE-3D) dataset comprises image data from direct human-robot interactions recorded in a controlled indoor environment and contains the three-dimensional positions of all target objects, including objects outside the robot's field of view. By fusing the aforementioned modalities using machine learning methods, target object determination is realized on the basis of this dataset and analysed with respect to model architecture, camera viewpoint, object configuration, and modality contribution. Finally, a proof-of-concept real-time implementation indicates the technical feasibility of the approach, whereas its validation in real-world cooperative environments remains future work.

![Overview of the ODE-3D dataset and its application: (a) the TIAGo humanoid robot used for data collection, (b) experimental setup used for data acquisition, and (c) live demonstration of multimodal fusion for attention-based target object determination.](/edison/assets/theme/images/publications/ode-3d.jpg)

<small>Figure 1 from the article &middot; Becker et al., *Scientific Reports* 16, 43056 (2026) &middot; [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)</small>

## The Dataset

ODE-3D was recorded in a user study with 17 participants over four days, with the TIAGo humanoid robot from PAL Robotics acting both as interaction partner and as the primary recording source via its integrated RGB-D camera. Three additional external RGB-D cameras distributed across the room provide further viewpoints. In each trial the robot verbally asks where a specific object is located and the participant shows it by pointing; gaze behaviour and head orientation were deliberately left uninstructed and emerge from the interaction itself.

The released dataset contains **1,015,529 images** from 16 subjects (one of the original 17 recordings was discarded due to damaged files), captured from six dynamic and three static perspectives. A total of 19 target objects — 15 at static positions and four placed dynamically — are annotated with their three-dimensional coordinates and tested at two different distances. Crucially, these coordinates also cover objects **outside** the camera's field of view, which existing gaze-target datasets such as GazeFollow or VideoAttentionTarget do not provide. Gaze directions, head poses and skeleton points are supplied as estimated annotations produced with L2CS-Net, 6DRepNet and MMPose.

## Method and Results

Rather than learning end-to-end from images, the approach uses the per-modality direction vectors as intermediate representations and combines them in a **late fusion** stage. A bidirectional long short-term memory network (BLSTM, ~61k parameters) consuming sequences of 21 frames centred on the pointing event achieved the lowest mean angular deviation among the evaluated architectures, ahead of CNN (8.47°), MLP (8.93°) and a Transformer variant that suffered from its much larger parameter count on the limited number of independent subjects.

| Configuration | Mean angular deviation |
|---|---|
| All cameras, complete dataset | 8.07° |
| TIAGo camera only | 6.08° |
| Best case (TIAGo camera, nearby static objects) | 4.96° |

The modality ablation shows that the pointing gesture is by far the most informative single cue at 8.05°, while head pose (22.56°) and gaze direction (25.66°) are weak on their own. Yet they are not redundant: adding them to the gesture reduces the error to 6.51° and 6.82° respectively, and fusing all three modalities yields the best result of 6.08° — a statistically significant improvement over the gaze-plus-gesture combination. Expressed spatially, 6.08° corresponds to a search radius of roughly 16 cm at 1.5 m and 32 cm at 3 m, which is intended to narrow the search space for a subsequent object detection or clarifying question rather than to identify an object outright.

A proof-of-concept real-time implementation on a RealSense D415 reaches an end-to-end latency of approximately 100 ms (10 predictions per second) with an angular deviation of around 6° in exploratory tests, indicating technical feasibility for integration into interactive robotic systems.

## Details

| | |
|---|---|
| **Authors** | Christian Becker, Magnus Jung, Thorsten Hempel, Ayoub Al-Hamadi |
| **Published in** | Scientific Reports 2026, 16(1), 43056 (Springer Nature) |
| **Published** | 17 December 2026 |
| **Keywords** | multimodal dataset, human-robot interaction, target object determination, gaze estimation, head pose, pointing gestures, late fusion, BLSTM |
| **DOI** | [10.1038/s41598-026-84225-4](https://doi.org/10.1038/s41598-026-84225-4) |
| **License** | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

## Fulltext Access

[https://doi.org/10.1038/s41598-026-84225-4](https://doi.org/10.1038/s41598-026-84225-4)

## Citation (BibTeX)

```bibtex
@article{becker2026ode3d,
  title={ODE-3D: a dataset for multimodal attention-based object detection in human--machine interaction},
  author={Becker, Christian and Jung, Magnus and Hempel, Thorsten and Al-Hamadi, Ayoub},
  journal={Scientific Reports},
  volume={16},
  number={1},
  pages={43056},
  year={2026},
  publisher={Nature Publishing Group},
  doi={10.1038/s41598-026-84225-4}
}
```
