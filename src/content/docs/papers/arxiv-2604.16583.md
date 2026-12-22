---
title: "Learning to Cache LoRA Adapters and Route Requests for Edge LLM Serving"
description: "Edge deployment of large language models increasingly relies on libraries of lightweight LoRA adapters, yet GPU memory can hold only a small subset, and accessing non-resident adapters incurs additional loading latency."
---

**评分：44/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2604.16583) · [PDF](https://arxiv.org/pdf/2604.16583)

## 一句话摘要

Edge deployment of large language models increasingly relies on libraries of lightweight LoRA adapters, yet GPU memory can hold only a small subset, and accessing non-resident adapters incurs additional loading latency.

## 为什么值得关注

待编辑增强。

## 摘要原文

Edge deployment of large language models increasingly relies on libraries of lightweight LoRA adapters, yet GPU memory can hold only a small subset, and accessing non-resident adapters incurs additional loading latency. This creates a two-timescale online control problem: on a slow timescale, the system selects which adapters remain resident, while on a fast timescale it routes each request to an adapter whose context-dependent utility is unknown a priori. The two decisions are coupled: the cache determines the cost of exploration, and the router determines which adapters receive feedback. We formulate this joint caching-and-routing problem as a two-timescale contextual bandit and develop three algorithms. POLAR combines cache-aware routing with fixed-epoch cache updates and provides a worst-case guarantee under arbitrary contexts. POLAR+ incorporates forced exploration and epoch doubling to achieve sublinear regret under stochastic regularity and cacheability conditions. POLAR-ET synchronizes optimistic cache selection and routing through time- and information-based triggers. Under i.i.d. contexts and linear rewards, POLAR-ET achieves gap-free $\widetilde{\mathcal{O}}(d\sqrt{NT})$ regret with exact cache optimization, without cacheability conditions or forced exploration, where $N$ is the adapter count, $d$ the context dimension, and $T$ the horizon. We establish complementary lower bounds and exploit the submodular cache objective to obtain sublinear approximation regret for heterogeneous adapter footprints and two-tier memory. In a prompt-level evaluation across 30 tasks with measured loading latencies, POLAR-ET reduces the utility gap to a task-aware reference by 15% compared with POLAR+ and by 20% to 22% compared with demand paging.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Shaoang Li, Jian Li
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
