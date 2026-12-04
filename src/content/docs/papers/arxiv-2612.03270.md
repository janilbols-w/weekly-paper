---
title: "Where Compression Hurts: Function-Space Sensitivity for Mixed-Precision Neural Network Quantization"
description: "Selecting layer-wise precision in mixed-precision post-training quantization requires a surrogate for the damage induced by each candidate compression action."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.03270) · [PDF](https://arxiv.org/pdf/2612.03270)

## 一句话摘要

Selecting layer-wise precision in mixed-precision post-training quantization requires a surrogate for the damage induced by each candidate compression action.

## 为什么值得关注

待编辑增强。

## 摘要原文

Selecting layer-wise precision in mixed-precision post-training quantization requires a surrogate for the damage induced by each candidate compression action. We study this problem in the function space of the pretrained network by propagating the \emph{actual} quantization direction $\Delta W_{l,a}$ through the logit Jacobian and measuring the first-order response $J_l\Delta W_{l,a}$ under Euclidean output geometry. This compression-direction sensitivity is label-independent once calibration inputs are fixed, and the retained tangent vectors support both additive scoring and explicit first-order interference analysis. Across three CNNs and a DeiT-Tiny transformer, the scores strongly rank realized compression damage, while the value of tangent interference is architecture-dependent. Exact isolated output-difference vectors show that preserving response direction is useful independently of JVPs, and controlled INT4/INT3/INT2 experiments expose a clear validity boundary: first-order fidelity is high at INT4, remains strong for viable INT3 substitutions, and deteriorates toward INT2. Exact-budget full-validation allocations further show that higher global rank correlation does not imply uniformly better constrained decisions. These results position first-order function-space sensitivity as a reusable diagnostic and allocation signal with an empirically characterized local regime, rather than as a universally dominant or computationally cheaper proxy.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int4, quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ravi Dhiman
- 发布：2026-12-02；更新：2026-12-03
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
