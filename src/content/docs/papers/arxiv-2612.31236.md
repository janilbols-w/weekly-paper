---
title: "SURE-AI: Single-pass Uncertainty Estimation for Reliable Edge AI Accelerators"
description: "Edge artificial intelligence systems require both efficient inference and reliable prediction."
---

**评分：40/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.31236) · [PDF](https://arxiv.org/pdf/2612.31236)

## 一句话摘要

Edge artificial intelligence systems require both efficient inference and reliable prediction.

## 为什么值得关注

待编辑增强。

## 摘要原文

Edge artificial intelligence systems require both efficient inference and reliable prediction. Existing Bayesian uncertainty methods provide reliable predictions, but they often rely on repeated inference passes or model ensembles, making them inapplicable for real-time safety-critical edge inference. This work proposes SURE-AI, a hardware-aware quantized framework for single-pass uncertainty estimation on multi-pillar spin-orbit torque magnetic random-access memory-based compute-in-memory (CiM) accelerators. The framework estimates last-layer weight uncertainty using a Kronecker-factored (KFAC) Laplace approximation and obtains predictive uncertainty through linearized predictive inference. Network weights and KFAC factors are quantized to the conductance states and incorporate process- and voltage-induced conductance variation during estimation. The proposed framework is evaluated on a CiM-based edge system with an ARM host processor, where it maintains stable uncertainty calibration under device variation and achieves uncertainty quality comparable to Deep Ensembles, while reducing area-delay-energy product by 14.6$\times$ over Monte Carlo Dropout and 9.1$\times$ over Deep Ensemble on ResNet-56.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: edge inference, hardware-aware
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Shanmukha Mangadahalli Siddaramu, Johannes Reibold, Kamel-Eddine Sadadou, Jonathan Miquel, Guillaume Prenat, Lorena Anghel, Michael Hefenbrock, Mehdi B. Tahoori
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
