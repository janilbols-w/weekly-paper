---
title: "Premix: Towards Optimal Caching for Hybrid LLM Serving"
description: "Prefix caching is essential for serving agentic workloads, yet it remains inefficient for hybrid LLMs, which combine standard attention with linear or sliding-window attention."
---

**评分：45/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.17776) · [PDF](https://arxiv.org/pdf/2612.17776)

## 一句话摘要

Prefix caching is essential for serving agentic workloads, yet it remains inefficient for hybrid LLMs, which combine standard attention with linear or sliding-window attention.

## 为什么值得关注

待编辑增强。

## 摘要原文

Prefix caching is essential for serving agentic workloads, yet it remains inefficient for hybrid LLMs, which combine standard attention with linear or sliding-window attention. Reusing a prefix requires the caches of all layers, but existing serving systems manage the key-value (KV) cache and the recurrent state separately, so much of their memory holds data that no request can reuse. Co-scheduling the two is fundamentally harder than managing a single KV cache, because the value of each cached object depends on which other objects are cached. We present Premix, a serving system that co-schedules all caches of a hybrid LLM on RadixGraph to serve agentic workloads efficiently. RadixGraph models the dependencies among different caches and the cost of recovering each of them, which enables provably near-optimal cache eviction. Premix further extends RadixGraph to tiered memory, request scheduling, and data-parallel replicas, closing the gaps between this theory. On three hybrid LLMs and realistic agentic workloads, Premix achieves 2.8--7.1$\times$ higher throughput, 1.9--2.0$\times$ lower mean time-to-first-token (TTFT), and 2.2--3.5$\times$ lower P99 TTFT on average than state-of-the-art LLM serving systems. In terms of cache miss penalty, it closes 59--99\% of the gap between vLLM and an offline optimal cache.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yi Pan, Yibo Wu, Kan Zhu, Ziming Mao, Shu Liu, Hanfei Yu, Yiyu Liu, William X. Zheng, Ziyun Chen, Xingyang Li, Hongtao Zhang, Yichuan Wang, Yibo Peng, Kunjun Li, Baris Kasikci, Ion Stoica
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
