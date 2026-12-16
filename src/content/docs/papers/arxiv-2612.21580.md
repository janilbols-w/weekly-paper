---
title: "Build on Recall: Query-reusable Just-in-Time Construction for On-Device Agent Memory"
description: "Agent memory is a key component of modern agentic systems."
---

**评分：50/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.21580) · [PDF](https://arxiv.org/pdf/2612.21580)

## 一句话摘要

Agent memory is a key component of modern agentic systems.

## 为什么值得关注

待编辑增强。

## 摘要原文

Agent memory is a key component of modern agentic systems. Existing agent memory typically involves three parts: memory construction, retrieval, and answer generation. Among them, memory construction often relies on multiple LLM calls to organize memory histories, introducing substantial time and token overhead. While this design can leverage powerful serving models to maintain high-quality long-term memories, it becomes costly when deployed on-device. On edge devices, token computation directly translates into repeated forward passes on local accelerators such as NPUs, increasing energy consumption and occupying limited system resources. To address these issues, we propose a just-in-time construction framework for agent memory. Instead of eagerly constructing memories when they are written into the memory store, we store raw memory regions with zero LLM cost to preserve the original information. Memory construction is performed on demand only after the query triggers memory regions, and the constructed long-term memory is retained for future reuse. This design exploits the locality and reusability of memory access. In addition, we introduce a prefix-aligned construction-answering pipeline that decouples answering and memory construction, and moves construction out of the end-to-end critical path. By organizing the contexts of the two LLM calls with a shared prefix, the construction task can reuse the KV cache generated during answering, substantially reducing its prefill computation cost and user-visible latency. Experiments across six datasets from three long-term memory benchmarks demonstrate that our approach generalizes across diverse workloads and scales, substantially reducing construction cost and response latency while maintaining strong answer accuracy.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 13 |
| practical impact | 13 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Kuai Yu, Shengwen Liang
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
