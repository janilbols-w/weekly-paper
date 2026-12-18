---
title: "EvoDP: Capacity- and Prefix-Aware Decode Rank Scheduling for Disaggregated LLM Serving"
description: "In prefill/decode (P/D) disaggregated LLM serving, data-parallel attention (DPA) partitions a decode instance into multiple ranks, each managing an independent, finite key-value (KV) cache."
---

**评分：42/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.26085) · [PDF](https://arxiv.org/pdf/2612.26085)

## 一句话摘要

In prefill/decode (P/D) disaggregated LLM serving, data-parallel attention (DPA) partitions a decode instance into multiple ranks, each managing an independent, finite key-value (KV) cache.

## 为什么值得关注

待编辑增强。

## 摘要原文

In prefill/decode (P/D) disaggregated LLM serving, data-parallel attention (DPA) partitions a decode instance into multiple ranks, each managing an independent, finite key-value (KV) cache. Greedy prefix affinity can exhaust memory on popular ranks and trap requests in local allocation queues, while load-only balancing sacrifices cached prefixes and re-transfers KV state. We present EvoDP, an intra-instance decode rank scheduler that delivers capacity-safe admission, high prefix reuse, and balanced multi-rank execution. EvoDP gates admission at the controller against asynchronous worker capacity, scores bounded preferred ranks by locality and multi-resource workload, and coordinates cross-rank spill with targeted queue-head protection. We evaluate EvoDP on GLM-5.3 across three prefill nodes and two decode nodes (40 H200 GPUs). On production trace replay, EvoDP cuts logical KV traffic by 45.6% and raises 4 s TTFT goodput by 3.9% over token-count balancing, while lowering TTFT p99 by 44.6% against cache-aware routing. Under decode memory pressure, EvoDP raises 4 s TTFT attainment to 92.0% (vs. 84.3% on token-count balancing and 61.5% on cache-aware routing) while reducing TTFT p99 by 44.9% and 89.8%.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zuxi Chen, Yuhuan Zhao, Mo Zhou, Jiawei Liang, Yiting Chen, Zibo Wang, Zhibin Wang, Sheng Zhong, Chen Tian
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
