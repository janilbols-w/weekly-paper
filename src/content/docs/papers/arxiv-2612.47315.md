---
title: "SailDSE: Selective and Adaptive Intervention with LLMs for Hardware Design Space Exploration"
description: "Large language models (LLMs) can guide hardware design-space exploration, but their usefulness varies across search states."
---

**评分：40/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.47315) · [PDF](https://arxiv.org/pdf/2612.47315)

## 一句话摘要

Large language models (LLMs) can guide hardware design-space exploration, but their usefulness varies across search states.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) can guide hardware design-space exploration, but their usefulness varies across search states. Some LLM invocations offer little improvement over continued numerical optimization and consume tokens without meaningfully advancing the search. The challenge is to determine whether, and how much, LLM guidance improves search quality under the same evaluation budget. We present SailDSE, which schedules bounded LLM interventions based on observed search progress and the remaining budgets. At each checkpoint, it chooses among continued numerical search, one-shot LLM guidance, and a bounded agent session, and reuses the returned guidance in later rounds. On three live Timeloop workloads, SailDSE raises anytime quality over Bayesian optimization (BO) on every task, by 47-76% per workload, and final designs are 26-39% better than BO's in energy, cycles, area, or their combination. Compared with a recent LLM-agent method, SailDSE reaches similar mean quality at 43% lower LLM cost. These results show that selective LLM guidance makes design-space exploration better than numerical search alone and cheaper than agent-driven search.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Xinhang Guo, Yujie Li, Chenyu Wang, Zishen Wan
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
