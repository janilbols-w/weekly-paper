---
title: "Does Better Rationale Generation Improve Classification? Context-Aware Fusion and Dual-Head Reasoning Distillation for Small Language Models"
description: "Small language models (SLMs) offer an attractive balance between semantic understanding and inference cost for large-scale classification."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.21229) · [PDF](https://arxiv.org/pdf/2612.21229)

## 一句话摘要

Small language models (SLMs) offer an attractive balance between semantic understanding and inference cost for large-scale classification.

## 为什么值得关注

待编辑增强。

## 摘要原文

Small language models (SLMs) offer an attractive balance between semantic understanding and inference cost for large-scale classification. However, numerical evidence extracted from contextual data is awkward to represent as text, and better generative reasoning does not necessarily imply better discriminative decisions. We investigate these challenges in query--product relevance classification with a context-aware dual-head framework. A lightweight multilayer perceptron integrates numerical statistics of the candidate set with a final-layer language-model representation, avoiding textual serialization of numerical features. A discriminative head predicts relevance, while the original language-model head provides structured teacher-rationale supervision during training. We further examine rejection sampling and group relative policy optimization (GRPO) for factor-level rationale optimization. Preliminary results on a query-disjoint binary adaptation of the public ESCI dataset suggest that numerical fusion improves ROC-AUC from approximately 0.69 to 0.70, with a further gain of approximately 35 basis points from joint rationale supervision. Subsequent GRPO increases agreement with teacher factors by approximately 100 basis points, while classification ROC-AUC and macro-F1 exhibit no discernible improvement in the preliminary comparison. These observations motivate evaluating generative supervision in terms of downstream decision utility rather than rationale agreement alone. The framework retains direct discriminative inference without autoregressive rationale decoding.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Guibin Chen
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
