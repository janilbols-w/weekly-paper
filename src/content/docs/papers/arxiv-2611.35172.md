---
title: "When, Which, and What to Fork: The Launch-Policy Design Space for LLM Agents"
description: "Agents built on LLMs are becoming a major workload for inference-serving systems."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2611.35172) · [PDF](https://arxiv.org/pdf/2611.35172)

## 一句话摘要

Agents built on LLMs are becoming a major workload for inference-serving systems.

## 为什么值得关注

待编辑增强。

## 摘要原文

Agents built on LLMs are becoming a major workload for inference-serving systems. Because a single attempt often fails, operators run many replicas of the same agent on each task. Each replica, however, is a stateful stream whose context grows over time. When many such streams share an engine, they can exhaust its fixed KV-cache memory and hit the memory wall: the entire batch slows down. We argue that the missing control layer lies at the client: when to start each agent and from what state. We propose a launch policy that paces admission by running leaders first, publishes milestones from their trajectories as checkpoints, and then releases followers by forking from selected checkpoints. On SWE-bench Verified, across more than 200 graded runs, we compare our leader-follower policy with fixed-window launches under the same live-concurrency cap. On our main task, for batches of 64 agents, even when fixed-window uses its fastest tested concurrency cap of 26, our policy reduces batch completion time by 20% and yields 1.36 times the solves per lane-hour, with similar mean resolve rates. For a larger batch of 128 agents with a concurrency cap of 32, switching to our policy reduces completion time by 37% and yields 1.7 times the solves per lane-hour. These gains come from the complete policy, and the comparisons do not isolate the contributions of checkpoint inheritance and selection. Everything runs client-side on an unmodified engine.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Zirui Wang, Mohamed M. Kassem, Adam Barker
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
