---
title: "Bounding Token Divergence to Unlock Stable Reinforcement Learning for Large Language Models"
description: "Decoupled reinforcement learning from verifiable rewards (RLVR) relies on separate inference and training engines that, despite sharing identical weights, assign different token-level probabilities due to floating-point non-determinism and stochastic expert routing."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > MoE 路由与专家优化

[论文原文](https://arxiv.org/abs/2612.42394) · [PDF](https://arxiv.org/pdf/2612.42394)

## 一句话摘要

Decoupled reinforcement learning from verifiable rewards (RLVR) relies on separate inference and training engines that, despite sharing identical weights, assign different token-level probabilities due to floating-point non-determinism and stochastic expert routing.

## 为什么值得关注

待编辑增强。

## 摘要原文

Decoupled reinforcement learning from verifiable rewards (RLVR) relies on separate inference and training engines that, despite sharing identical weights, assign different token-level probabilities due to floating-point non-determinism and stochastic expert routing. The resulting importance-sampling corruption destabilizes policy-gradient training, particularly for Mixture-of-Experts (MoE) models. We first examine IcePop, a token-level ratio mask that eliminates extreme discrepancies between inference and training probabilities and restores training stability. Analysis reveals, however, that any constant ratio threshold over-masks low-probability tokens because the softmax partition function attenuates perturbations for frequent tokens while leaving rare tokens disproportionately vulnerable to them. We then propose KPop, which replaces the fixed ratio window with a symmetric binary KL divergence criterion. The binary KL naturally widens its tolerance at low token probability and tightens it at high probability, matching the heteroscedastic noise structure. The symmetric formulation further eliminates directional leakage inherent in one-sided constraints. Experiments on dense and MoE architectures across mathematical reasoning benchmarks show that KPop retains significantly more rare-token gradient signal than existing methods while improving both training stability and final evaluation accuracy.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: expert routing
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yan Sun, Jia Guo, Zhenyu Huang, Zihao Wang, Zujie Wen, Zhiqiang Zhang, Jun Zhou, Stanley Kok
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
