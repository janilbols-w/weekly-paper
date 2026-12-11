---
title: "LinkEdit: Linking Edited Facts with Internal Beliefs for Knowledge Editing"
description: "Knowledge editing (KE) aims to update knowledge according to new facts in large language models (LLMs) while preserving unrelated knowledge."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.09853) · [PDF](https://arxiv.org/pdf/2612.09853)

## 一句话摘要

Knowledge editing (KE) aims to update knowledge according to new facts in large language models (LLMs) while preserving unrelated knowledge.

## 为什么值得关注

待编辑增强。

## 摘要原文

Knowledge editing (KE) aims to update knowledge according to new facts in large language models (LLMs) while preserving unrelated knowledge. Existing KE methods exhibit limited portability, highlighting a bottleneck in multi-hop reasoning that involves combining edited facts with pre-existing knowledge encoded in the model. To this end, we propose LinkEdit, which explicitly trains the model to link edited facts with its pre-existing knowledge. Specifically, we draw on the model's internal beliefs, i.e., the subset of pre-existing knowledge that can be explicitly elicited from the model, and organize them with edited facts into an internal belief graph. From this graph, we derive knowledge-linking tasks that require the model to identify relational paths connecting given entity pairs. We then train the model on the knowledge-linking tasks using hyperbolic-guided on-policy self-distillation (HG-OPSD). During training, obsolete knowledge that conflicts with updated facts can interfere with the editing process by undermining the reliability of teacher supervision. To mitigate this interference, HG-OPSD adopts a hyperbolic semantic reweighting mechanism that uses nested hyperbolic cones to distinguish potentially interfering semantics from unrelated or update-consistent semantics, enabling selective downweighting of unreliable teacher supervision. Extensive experiments across text-only, text-to-visual, and multimodal knowledge editing settings demonstrate that LinkEdit improves knowledge portability while maintaining competitive performance on other editing metrics. Code is available at https://github.com/WeiWu2025/LinkEdit.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Wei Wu, Yuwei Wu, Xiaomeng Fan, Mingyang Gao, Chunbai Wu, Zhi Gao, Che Sun
- 发布：2026-12-06；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/WeiWu2025/LinkEdit](https://github.com/WeiWu2025/LinkEdit)
- 阅读深度：metadata
