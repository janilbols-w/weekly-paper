---
title: "Reconciling Conflicting Signals in LLM Post-Training"
description: "Training a language model on its own responses can exploit three complementary signals: a response-level verifier outcome, a token-level teacher-student discrepancy, and a teacher-adaptation signal induced by post-training."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.37385) · [PDF](https://arxiv.org/pdf/2611.37385)

## 一句话摘要

Training a language model on its own responses can exploit three complementary signals: a response-level verifier outcome, a token-level teacher-student discrepancy, and a teacher-adaptation signal induced by post-training.

## 为什么值得关注

待编辑增强。

## 摘要原文

Training a language model on its own responses can exploit three complementary signals: a response-level verifier outcome, a token-level teacher-student discrepancy, and a teacher-adaptation signal induced by post-training. However, these signals differ in scale and can prescribe conflicting update directions, making their joint integration challenging. We introduce MOPA (Multi-Signal Optimization with Probabilistic Advantage), the first three-signal fusion framework. MOPA maps each raw signal to a comparable probability of the true advantage being positive. Joint Bayesian inference from all observed signals then yields a posterior mean direction that serves as the surrogate advantage. The resulting fusion behavior interpolates between majority voting and weighted linear aggregation. This flexibility mitigates scale dominance while preserving signal strength for conflict resolution. Experiments on mathematical and code reasoning show that MOPA improves teacher-normalized aggregate performance over strong on-policy distillation baselines across same-size, size-mismatched, and multi-teacher settings.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zhouyang Yu, Shiqi Liu, Zeyu He, Feihong Zhang, Jing Su, Kai Yu, Yang Guan, Shengbo Eben Li
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
