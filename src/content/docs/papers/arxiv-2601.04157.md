---
title: "FLEx: Learning from Few Verified Explanations through Prompting and Context Distillation"
description: "Language models often repeat errors that a short explanation can correct on an individual example."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2601.04157) · [PDF](https://arxiv.org/pdf/2601.04157)

## 一句话摘要

Language models often repeat errors that a short explanation can correct on an individual example.

## 为什么值得关注

待编辑增强。

## 摘要原文

Language models often repeat errors that a short explanation can correct on an individual example. We study how to turn a few such explanations into reusable guidance. FLEx selects representative training errors, verifies that each explanation corrects the target model's response, and summarizes the explanations into a shared instruction. Candidate summaries are ranked by the alignment between their induced representation changes and those induced by the verified explanations, with weights reflecting error-cluster frequency. The resulting instruction can be used as a system-prompt addition (FLEx-P) or transferred into a low-rank adapter by context distillation (FLEx-D). Across 13 models, FLEx-P improves the reported mean score over zero-shot chain-of-thought by 8.0 percentage points on CounterBench, 2.5 on GSM8K, and 11.8 on ReasonIF, using 4-11 verified explanations per model-dataset pair. It has the highest mean score among the evaluated implementations on CounterBench and ReasonIF; self-consistency performs better on GSM8K. A separate distillation study explores applying corrective guidance without a summary at inference. Ablations and transfer experiments characterize when the guidance helps, its dependence on the target model, and the limits of the available distillation comparisons.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 13 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Adar Avsian, Christopher Richardson, Anirudh Sundar, Larry Heck
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
