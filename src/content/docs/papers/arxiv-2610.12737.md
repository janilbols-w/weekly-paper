---
title: "Kernelized Parameter Sensitivity Atlases for Amortized Conditional Interpretability"
description: "Gradient-based attribution provides input-specific information about model parameters, but computing it via backpropagation for many samples is expensive, while static importance scores discard input dependence."
---

**评分：47/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2610.12737) · [PDF](https://arxiv.org/pdf/2610.12737)

## 一句话摘要

Gradient-based attribution provides input-specific information about model parameters, but computing it via backpropagation for many samples is expensive, while static importance scores discard input dependence.

## 为什么值得关注

待编辑增强。

## 摘要原文

Gradient-based attribution provides input-specific information about model parameters, but computing it via backpropagation for many samples is expensive, while static importance scores discard input dependence. We derive KPSA (Kernelized Parameter Sensitivity Atlas) from a block decomposition of the empirical neural tangent kernel. KPSA measures the normalized sensitivity of parameter groups for a functional on a fixed set of source inputs and estimates it for unseen inputs from their representation with a lightweight kernel. We derive bounds that separate finite-source from representation error and give margin-based top-$k$ recovery. In vision, forecasting, and protein models, the parameter groups KPSA selects attain much of the perturbation susceptibility of a first-order backpropagation oracle across a fivefold range of budgets, and in vision and forecasting they form sparse sensitivity circuits that extend across depth and vary systematically with the input. When KPSA localizes MLP features in transformers, it retains 82% of the gap between a backpropagation oracle and a constant-sensitivity baseline on vision and 68% on protein modeling, and on vision it raises batched query throughput 4.2x and lowers peak GPU memory 8.9x. An 800-image vision atlas still recovers 74% of the gap, and with 16 functionals sharing one query space, end-to-end throughput rises to 17x that of attribution. Parameter sensitivity can be estimated from a compact atlas instead of recomputed for every input, a step toward scalable conditional interpretability.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Davide Wiest, Ahanaf Hasan Ariq, Abdul Monaf Chowdhury
- 发布：2026-10-12；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/Axym-Labs/kpsa](https://github.com/Axym-Labs/kpsa)
- 阅读深度：metadata
