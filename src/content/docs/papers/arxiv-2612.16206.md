---
title: "Coordinated KV Cache Residency and Adaptive Prefix Eviction for Agentic LLM Serving"
description: "Agentic LLM workloads send long multi-turn prompts with short outputs, so reusing the key-value (KV) cache of repeated prefixes is the main lever for reducing time-to-first-token (TTFT)."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](http://arxiv.org/abs/2612.16206v1) · [PDF](https://arxiv.org/pdf/2612.16206v1)

## 一句话摘要

Agentic LLM workloads send long multi-turn prompts with short outputs, so reusing the key-value (KV) cache of repeated prefixes is the main lever for reducing time-to-first-token (TTFT).

## 为什么值得关注

待编辑增强。

## 摘要原文

Agentic LLM workloads send long multi-turn prompts with short outputs, so reusing the key-value (KV) cache of repeated prefixes is the main lever for reducing time-to-first-token (TTFT). Serving systems spread this cache over the accelerator memory of multiple data-parallel instances and a shared host-memory pool, yet use the aggregate capacity poorly: tiers keep duplicate copies, instances cannot see each other's caches, and eviction policies model prefix reuse only coarsely. We formulate multi-instance KV caching as maximizing reachable prefix reuse under a global memory budget. CoRE (Coordinated Residency Engine) manages each KV block as one globally shared logical object that every instance can reach, and reclaims duplicate copies first. APP (Adaptive Prefix Portfolio) evicts first the suffixes that context rewriting has made unusable, measures revisit gaps in interleaved requests rather than elapsed time alone, and switches online among three return-time models. On four agentic coding workloads served by vLLM with Mooncake, CoRE reduces mean TTFT by up to 38% with a host tier and 52% without one, and APP alone reduces it by up to 34%. In simulation, APP raises the contiguous-prefix hit rate by 6.4 points over LRU.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Chaofan Ling, Xuebing Yu, Yingquan Wang, Entong Li, Shihao Zhang, Lina Lu, Rongzhao Zhang, Shiliang Fan, Cong Pan, Xianggen Cheng, Li Zeng
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
