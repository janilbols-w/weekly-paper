---
title: "EO-DINO: Self-Distillation with No Labels for Earth Observation"
description: "We introduce EO-DINO, an Earth observation foundation model that extends DINO-style self-distillation to optical and radar imagery through sensor-specific inputs and a shared encoder."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.18500) · [PDF](https://arxiv.org/pdf/2612.18500)

## 一句话摘要

We introduce EO-DINO, an Earth observation foundation model that extends DINO-style self-distillation to optical and radar imagery through sensor-specific inputs and a shared encoder.

## 为什么值得关注

待编辑增强。

## 摘要原文

We introduce EO-DINO, an Earth observation foundation model that extends DINO-style self-distillation to optical and radar imagery through sensor-specific inputs and a shared encoder. The model combines a shared vision encoder with three lightweight sensor-specific input adapters. A wavelength-conditioned dynamic hypernetwork supports different optical band configurations when wavelengths are provided, such as Sentinel-2 and Landsat; dedicated RGB and convolutional SAR adapters process high-resolution RGB and dual-polarization radar imagery. Training follows a teacher-student framework using an exponential-moving-average teacher and augmented global and local views. Sketched Isotropic Gaussian Regularization (SIGReg) complements self-distillation by encouraging the learned image representations to follow an isotropic Gaussian distribution, while masked patch prediction preserves spatial information. Together, these objectives learn image-level and local representations without labels. Pretraining uses multispectral optical and dual-polarization SAR observations alongside sub-meter-resolution RGB imagery, without requiring paired acquisitions across sensors. Across 18 classification, segmentation, and change-detection tasks, EO-DINO achieves the best average rank among the evaluated models and leads on six tasks, supporting high-resolution RGB, multispectral, and radar inputs within one model.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Gajesh Ladhar, Shashank Vasisht, Bharati Khanijo, Prajwal S, Rohit Singh
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
