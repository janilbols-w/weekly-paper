---
title: "BraidKV: Bandwidth-Demand-Aware KV Cache Placement for Agentic LLM Serving"
description: "Agentic LLM workloads reuse long, growing contexts across many turns."
---

**评分：38/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](http://arxiv.org/abs/2612.16196v1) · [PDF](https://arxiv.org/pdf/2612.16196v1)

## 一句话摘要

Agentic LLM workloads reuse long, growing contexts across many turns.

## 为什么值得关注

待编辑增强。

## 摘要原文

Agentic LLM workloads reuse long, growing contexts across many turns. Serving systems therefore cache KV tensors in a storage hierarchy of HBM, DRAM, and SSD, and overlap KV loading with prefill computation layer by layer. To decide which tier holds each KV, existing systems rely on reuse probability, keeping the KV most likely to be reused in the fastest tiers. We observe that under layerwise overlap, this criterion misses what causes GPU stalls: a lower-tier hit stalls the GPU only when loading falls behind computation, so the KV reused soonest may not need to reside in the fastest tier. We present BraidKV, which places KV by how fast each request must load it rather than how soon the KV will be reused. BraidKV splits each request's KV blocks across tiers so that their concurrent loading keeps pace with prefill. It predicts each request's loading-time budget from its tool call, chooses splits with minimal fast-tier occupancy, evicts the blocks that add the least stall under contention, and overlaps eviction with loading so that KV can be stored without replicas. Across two agentic workloads and three models, BraidKV reduces GPU stall time by up to 90.7% and improves mean TTFT by 1.1-5.9$\times$ compared with state-of-the-art systems.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Qijing Li, Chiheng Lou, Wencong Lin, Hao Wang, Ying Zhang, Kaiqiang Xu, Kai Chen
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
