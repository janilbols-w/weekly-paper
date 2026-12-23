---
title: "Length Penalties Make Chain-of-Thought Less Monitorable"
description: "Recent work trains reasoning models with length penalties to curb overthinking and cut inference cost."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2607.09786) · [PDF](https://arxiv.org/pdf/2607.09786)

## 一句话摘要

Recent work trains reasoning models with length penalties to curb overthinking and cut inference cost.

## 为什么值得关注

待编辑增强。

## 摘要原文

Recent work trains reasoning models with length penalties to curb overthinking and cut inference cost. We show that these penalties make the chain of thought less monitorable. A length-compressed model still lets misleading hints steer its answers, but it verbalizes their influence less often. We train Qwen3-4B and Qwen3-14B with reinforcement learning under length penalties targeting 60% down to 30% of baseline chain-of-thought length, then evaluate them with nine types of biasing hints on held-out MMLU-Pro-R and four transfer benchmarks. A chain is faithful when an LLM monitor can tell from it that the hint influenced the answer. At the 30% target, accuracy stays near baseline and wrong-answer hints still switch answers at near-baseline rates, yet faithfulness drops on every evaluation set for both models (a 39% relative drop for Qwen3-14B and 35% for Qwen3-4B on MMLU-Pro-R). A control trained with the same correctness and format rewards but no length penalty raises faithfulness in 17 of 20 evaluation settings. Across both model sizes and all five evaluation sets, compressed chains mention the hint 7 to 35 percentage points less often than baseline chains shortened to the same length by random sentence deletion, so brevity alone cannot explain the drop. Length penalties thus reduce inference cost while making the influence of misleading hints harder to detect.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 13 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: compressed model
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Bryce Little
- 发布：2026-09-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
