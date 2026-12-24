---
title: "Design and training of error-robust large-scale AI models for zero-touch deployment on photonic tensor train accelerators"
description: "Photonic tensor train AI accelerators promise to reduce the energy demand and computation cost of inference for AI models."
---

**评分：38/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.36956) · [PDF](https://arxiv.org/pdf/2612.36956)

## 一句话摘要

Photonic tensor train AI accelerators promise to reduce the energy demand and computation cost of inference for AI models.

## 为什么值得关注

待编辑增强。

## 摘要原文

Photonic tensor train AI accelerators promise to reduce the energy demand and computation cost of inference for AI models. However, hardware non-idealities introduce errors that significantly deteriorate model accuracy when deployed on photonic accelerators, especially for large models. While errors can be partly mitigated by characterizing all non-idealities, this requires time- and cost-intensive calibration for each individual accelerator chip. We demonstrate a digital twin framework for training error-robust AI models in a hardware-aware way for zero-touch deployment, i.e., without individual chip calibration. For machine vision tasks assuming typical non-idealities, we demonstrate in simulation tensor train models corresponding to multilayer perceptrons with up to 1.3 million parameters deployed on photonic accelerators without any calibration. For Fashion-MNIST, 90% of simulated photonic chips achieve an accuracy within 2 percentage points of the corresponding model running on a digital computer.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator, hardware-aware
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Anferney Walther, Mat\v{e}j Hejda, Thomas Van Vaerenbergh, Fabian B\"ohm
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
