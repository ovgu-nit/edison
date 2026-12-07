---
title: "Vision on the Warehouse Floor: Perceptive HRI for Autonomous Forklifts"
description: An integrated vision system for autonomous forklifts combining RGB-only 6D pallet pose estimation, trained purely on synthetic data, with gesture- and face-based human-robot interaction on edge hardware.
background: /assets/theme/images/title-img.png
image: /assets/theme/images/publications/vision-on-the-warehouse-floor.png
author: "Magnus Jung, Thorsten Hempel, Paul Schulz, Ayoub Al-Hamadi"
categories: [Publication]
doi: "10.3390/robotics15100191"
conference: "**Robotics 2026**, 15(10), 191 &middot; MDPI &middot; [doi.org/10.3390/robotics15100191](https://doi.org/10.3390/robotics15100191)"
tags: [publication, autonomous forklifts, 6D pose estimation, human-robot interaction, gesture recognition, face recognition]
---

## Abstract

Autonomous forklifts in dynamic industrial facilities must simultaneously solve precise pallet perception and safe, accountable human-robot interaction, challenges that have rarely been tackled together on real edge hardware. To address this, we propose an RGB-only six-degree-of-freedom (6D) pallet pose estimation pipeline optimized for real-time deployment on an onboard edge device and trained entirely on a synthetic dataset. On three real industrial test sequences our method achieves an average area under the accuracy-threshold curve (AUC) of 0.484, compared with 0.085 for the Deep Object Pose Estimation (DOPE) baseline. Hence, we drastically reduce the sim-to-real gap that had until now prevented the use of purely synthetic training in this domain.

The system is completed by two human-robot interaction (HRI) modules: a skeleton-based gesture recognizer and a face recognition pipeline with role-based access control including a safety-by-design protocol that keeps the emergency stop accessible to any person regardless of authorization state. Full evaluation on the vehicle in a real-world intralogistics facility demonstrates real-time end-to-end operation across all three modules, from gesture-based login and operator identification to autonomous pallet engagement.

## Details

| | |
|---|---|
| **Authors** | Magnus Jung, Thorsten Hempel, Paul Schulz, Ayoub Al-Hamadi |
| **Published in** | Robotics 2026, 15(10), 191 (MDPI) |
| **Published** | 30 September 2026 |
| **Keywords** | autonomous forklifts, 6D pose estimation, synthetic data, sim-to-real, human-robot interaction, gesture recognition, face recognition, intralogistics |
| **DOI** | [10.3390/robotics15100191](https://doi.org/10.3390/robotics15100191) |
