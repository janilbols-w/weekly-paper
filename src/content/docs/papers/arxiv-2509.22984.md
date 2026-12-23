---
title: "From Deferral to Learning: Online In-Context Knowledge Distillation for LLM Cascades"
description: "Standard LLM cascades improve efficiency by deferring difficult queries from weak to strong models."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2509.22984) · [PDF](https://arxiv.org/pdf/2509.22984)

## 一句话摘要

Standard LLM cascades improve efficiency by deferring difficult queries from weak to strong models.

## 为什么值得关注

待编辑增强。

## 摘要原文

Standard LLM cascades improve efficiency by deferring difficult queries from weak to strong models. However, these systems are typically static: when faced with repeated or semantically similar queries, they redundantly consult the expensive model, failing to adapt during inference. To address this, we propose Inter-Cascade, an online, interactive framework that transforms the strong model from a temporary helper into a long-term teacher. In our approach, when the strong model resolves a deferred query, it generates a generalized, reusable problem-solving strategy. These strategies are stored in a dynamic repository and retrieved via similarity matching to augment the weak model's context for future queries. This enables the weak model to "learn" on the job without expensive parameter fine-tuning; mechanically, Inter-Cascade is online retrieval-augmented prompting over the strong model's accumulated problem-solving experience, and no model parameters are updated. Empirically, with GPT-3.5-turbo as the weak model and Gemini-2.0-flash as the strong model, Inter-Cascade outperforms the calibrated static cascade baseline on multiple benchmarks, improving weak model and overall system accuracy by up to 33.06 percent and 6.35 percent, while reducing strong model calls by up to 48.05 percent and cutting the corresponding strong-model API fees by up to 49.63 percent. Inter-Cascade is a modular strategy-reuse layer that composes with confidence-based LLM cascades. We further find that in-context strategy transfer appears to require a minimum level of weak-model capability: for an 8B open-source weak model, the same strategy exemplars reduce accuracy rather than improve it, suggesting that the weak model must be strong enough to exploit abstract guidance before it can benefit. We analyze this failure mode and delimit the conditions under which the gains hold.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 8 |
| reproducibility | 3 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yu Wu, Shuo Wu, Ye Tao, Yansong Li, Anand D. Sarwate
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
