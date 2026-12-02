---
title: "CoHiD: Confidence-Aware Hyperbolic Image-to-LiDAR Distillation for LiDAR Representation Learning"
description: "Learning robust LiDAR representations is critical for autonomous systems, yet dense 3D annotation is expensive and difficult to scale."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.38061) · [PDF](https://arxiv.org/pdf/2611.38061)

## 一句话摘要

Learning robust LiDAR representations is critical for autonomous systems, yet dense 3D annotation is expensive and difficult to scale.

## 为什么值得关注

待编辑增强。

## 摘要原文

Learning robust LiDAR representations is critical for autonomous systems, yet dense 3D annotation is expensive and difficult to scale. Image-to-LiDAR distillation offers a scalable alternative by transferring semantic knowledge from pre-trained Vision Foundation Models without requiring annotated 3D data. However, existing approaches typically align corresponding image and LiDAR features in Euclidean space and treat visual supervision uniformly, despite substantial variation in semantic specificity and correspondence reliability. We introduce CoHiD, a confidence-aware image-to-LiDAR distillation framework that operates in hyperbolic space. Specifically, we embed cross-modal features in the unit Poincar\'e ball and use hyperbolic radial distance as a confidence proxy, emphasizing informative teacher signals while suppressing uncertain ones. We further perform distillation at three complementary scales. Pixel-to-point alignment transfers fine-grained visual information, superpixel-to-superpoint alignment promotes region-level semantic consistency and reduces sensitivity to individual correspondence errors, and global alignment preserves scene-level semantic context. Together, these components enable selective and structured transfer of semantic knowledge from pre-trained vision foundation models to LiDAR representations. Extensive experiments on five large-scale autonomous driving benchmark settings demonstrate improved downstream LiDAR semantic segmentation, together with stronger robustness under corruptions and cross-domain shifts.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Kaushik Roy, Saimunur Rahman, Sutharsan Mahendran, David Hall, Sagun Singh Shrestha, Peyman Moghadam
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
