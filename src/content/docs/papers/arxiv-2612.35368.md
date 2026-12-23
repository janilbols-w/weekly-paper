---
title: "Portable In-Context Sets for Tabular Foundation Models via Derivative-Free Evolutionary Prototype Generation"
description: "Tabular foundation models use labeled examples as context, with the computational cost of standard attention growing quadratically with context size."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.35368) · [PDF](https://arxiv.org/pdf/2612.35368)

## 一句话摘要

Tabular foundation models use labeled examples as context, with the computational cost of standard attention growing quadratically with context size.

## 为什么值得关注

待编辑增强。

## 摘要原文

Tabular foundation models use labeled examples as context, with the computational cost of standard attention growing quadratically with context size. Smaller contexts can reduce inference costs, and at a fixed size, synthetic examples may preserve predictive performance better than selected training instances. Prior work has relied on predictor gradients or model-specific context representations, leaving open whether class probabilities suffice to learn a compact synthetic context in the original feature space. We introduce PICS (Portable In-Context Sets), a derivative-free dataset distillation method that uses differential evolution to optimize the feature values of synthetic examples. PICS scores each candidate by comparing the frozen predictor's class probabilities under that context with the teacher's out-of-fold probabilities for every training instance, with additional supervision from observed labels. PICS builds a single global context in the original feature space that can be reused unchanged across compatible models. At a 1% context budget, PICS with TabPFN retains an average of 93.3% of the full-context ROC AUC across all 38 classification datasets in TabArena v0.1. This trend holds across models, with transferred contexts retaining an average of 90.1% of the target models' full-context AUC over nine source-target pairs. Our runtime analysis shows that reusing a context for batched inference can offset its construction cost relative to sequential query-specific nearest-neighbor retrieval. Code, configurations, and results are available at https://github.com/oroelipas/PICS.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Oroel Ipas, Guillermo Gomez-Trenado, Roc\'io Romero-Zaliz, Isaac Triguero
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/oroelipas/PICS](https://github.com/oroelipas/PICS)
- 阅读深度：metadata
