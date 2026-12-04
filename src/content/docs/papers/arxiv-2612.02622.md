---
title: "Accelerating Complex-valued Uncertainty Estimation via Sparsity Exploration and Exploitation"
description: "Magnetic resonance fingerprinting (MRF) estimates multiple tissue parameters from complex-valued signals and is increasingly explored for quantitative imaging in oncology and radiotherapy."
---

**评分：51/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.02622) · [PDF](https://arxiv.org/pdf/2612.02622)

## 一句话摘要

Magnetic resonance fingerprinting (MRF) estimates multiple tissue parameters from complex-valued signals and is increasingly explored for quantitative imaging in oncology and radiotherapy.

## 为什么值得关注

待编辑增强。

## 摘要原文

Magnetic resonance fingerprinting (MRF) estimates multiple tissue parameters from complex-valued signals and is increasingly explored for quantitative imaging in oncology and radiotherapy. Complex-valued neural networks (CVNNs) process these signals to predict tissue parameters while preserving the coupling between their real and imaginary parts, but their predictions are deterministic and cannot flag unreliable outputs. Bayesian complex-valued neural networks (BayesCVNN) provide uncertainty estimates at the cost of repeated stochastic inference. This work presents an algorithm-hardware co-design framework that exploits two types of sparsity in such models: Bayesian-layer sparsity, from making only a subset of layers Bayesian, and activation sparsity, from the dropout operations. A sparsity-aware exploration framework jointly searches Bayesian-layer configurations and dropout rates for real and imaginary parts. A customized FPGA accelerator employs column-wise sparse matrix-vector multiplication to turn the explored sparsity into latency reduction, with runtime-adaptable scheduling to accommodate hybrid layer types. Experiments conducted on the AMD VCK190 demonstrate the design achieves 1.09x to 3.25x speedup and 9.7x to 28.8x lower energy costs compared with GeForce RTX 3090 Ti GPU baselines, while consuming only 11.3% of the GPU's power.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 16 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: sparsity
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Zehuan Zhang, Quan Deng, Wenxi Gao, Hao Mark Chen, Andreas Wetscherek, Ce Guo, Zhiqiang Que, Wayne Luk
- 发布：2026-12-01；更新：2026-12-03
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
