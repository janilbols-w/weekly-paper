---
title: "Measure Once, Search Anywhere: Cross-GPU Energy Prediction for Sustainable Model Design"
description: "The energy a deployed vision model consumes is determined jointly by its architecture and by the GPU it runs on---yet designing models for a target device today requires measuring candidates on that device."
---

**评分：38/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.22986) · [PDF](https://arxiv.org/pdf/2612.22986)

## 一句话摘要

The energy a deployed vision model consumes is determined jointly by its architecture and by the GPU it runs on---yet designing models for a target device today requires measuring candidates on that device.

## 为什么值得关注

待编辑增强。

## 摘要原文

The energy a deployed vision model consumes is determined jointly by its architecture and by the GPU it runs on---yet designing models for a target device today requires measuring candidates on that device. We present MOSA (Measure Once, Search Anywhere), a hardware-aware model-design framework whose energy oracle is measured once, on a pool of reference GPUs, and thereafter transfers to unseen devices without any further profiling. A PCA-based anomaly router decides from hardware specifications alone whether a target GPU should be served by a gradient-boosted tree or by an ensemble of tabular transformers, keeping cross-GPU energy prediction below 10% MAPE on devices unseen during training. Accuracy is estimated without any candidate training via a log z-score ensemble of zero-cost proxies. Together, the two surrogates allow a multi-objective evolutionary search to operate under a hard Joule budget for a GPU the practitioner does not yet own, returning Pareto-optimal ConvNets in under 30 minutes on a single workstation. Trained on ImageNet-1K under a unified recipe, the discovered models consume roughly 40% less energy at matched accuracy---or gain 2.5% top-1 accuracy at matched energy---relative to strong efficient baselines.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: hardware-aware
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zeyu Yang, Wes Armour
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
