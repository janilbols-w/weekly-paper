---
title: "Physics-Based Scientific Machine Learning Framework for Attenuation-Aware X-ray Fluorescence Tomography"
description: "X-ray fluorescence tomography enables three-dimensional elemental mapping, but quantitative modeling is complicated by attenuation of both the incident X-rays and the emitted fluorescence photons."
---

**评分：38/100** · AI 基础设施 > 服务平台 > 可观测性与 Benchmark

[论文原文](https://arxiv.org/abs/2612.35573) · [PDF](https://arxiv.org/pdf/2612.35573)

## 一句话摘要

X-ray fluorescence tomography enables three-dimensional elemental mapping, but quantitative modeling is complicated by attenuation of both the incident X-rays and the emitted fluorescence photons.

## 为什么值得关注

待编辑增强。

## 摘要原文

X-ray fluorescence tomography enables three-dimensional elemental mapping, but quantitative modeling is complicated by attenuation of both the incident X-rays and the emitted fluorescence photons. Here, we present a physics-based, differentiable forward model that incorporates incident-beam attenuation and fluorescence self-absorption using GPU-native tensor operations. Incident attenuation is evaluated by cumulative summation, while geometry-dependent fluorescence self-absorption is reformulated as convolution with a detector-specific transport kernel. This formulation enables fast, parallel, and differentiable simulation that can be embedded within iterative reconstruction and broader scientific machine-learning workflows. Synthetic studies show that attenuation-aware modeling substantially improves reconstruction relative to conventional Radon-based approaches and reveal regimes in which limited measurement sensitivity imposes intrinsic recovery limits. We further introduce the Fluorescence Observability Map, a physics-based quantity that estimates the fraction of each voxel's fluorescence contribution expected to remain represented in the acquired data. Because it can be evaluated before fluorescence acquisition when attenuation maps are available, it can help predict poorly observable regions and inform experimental design. Applied to experimental Arabidopsis seed tomography, the forward model corrects attenuation-induced intensity underestimation and improves recovery of strongly self-absorbed low-energy fluorescence signals.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: observability
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Mani Valleti, Lin Yang, Xiaogang Yang
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
