---
title: "PhysCache: Training-Free Physics-Aware KV Cache Compression for Spatiotemporal Forecasting"
description: "Transformer-based spatiotemporal forecasting models have demonstrated substantial potential for learning complex physical dynamics, yet their deployment remains constrained by the growing memory and computational costs of key-value (KV) caches during long-horizon autoregressive inference."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.48432) · [PDF](https://arxiv.org/pdf/2612.48432)

## 一句话摘要

Transformer-based spatiotemporal forecasting models have demonstrated substantial potential for learning complex physical dynamics, yet their deployment remains constrained by the growing memory and computational costs of key-value (KV) caches during long-horizon autoregressive inference.

## 为什么值得关注

待编辑增强。

## 摘要原文

Transformer-based spatiotemporal forecasting models have demonstrated substantial potential for learning complex physical dynamics, yet their deployment remains constrained by the growing memory and computational costs of key-value (KV) caches during long-horizon autoregressive inference. Existing KV cache compression methods predominantly rely on attention statistics, token recency, or representation redundancy, without explicitly considering underlying physical dynamics. Consequently, they may discard physically informative representations essential for accurate long-term forecasting. We propose PhysCache, a training-free physics-aware KV cache compression framework that incorporates physical inductive biases into inference-time memory management without modifying model parameters or requiring additional training. PhysCache integrates temporal variations, spatial gradients, governing-equation residuals, and attention-based relevance to selectively retain physically informative tokens under constrained memory budgets. By accounting for the dynamical significance of historical representations, PhysCache aims to preserve predictive accuracy and physical consistency while reducing memory consumption and attention computation. The framework operates on pretrained causal spatiotemporal Transformers without additional training or architectural modification. We establish an evaluation framework across diverse physical systems to investigate accuracy-efficiency trade-offs under varying cache budgets, focusing on long-horizon forecasting, physical consistency, and computational scalability. By extending physical inductive biases from training-time learning to inference-time resource allocation, PhysCache introduces a new perspective on efficient scientific machine learning, in which physical knowledge guides not only what neural networks learn but also what they remember during inference.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Keonvin Park, Yeonseok Lee
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
