---
title: "MonoKV: A SuperPOD-Native Unified KVCache Pool for Efficient LLM Serving"
description: "LLM serving increasingly depends on effective KVCache capacity to retain reusable context and sustain concurrent requests."
---

**评分：48/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.31925) · [PDF](https://arxiv.org/pdf/2612.31925)

## 一句话摘要

LLM serving increasingly depends on effective KVCache capacity to retain reusable context and sustain concurrent requests.

## 为什么值得关注

待编辑增强。

## 摘要原文

LLM serving increasingly depends on effective KVCache capacity to retain reusable context and sustain concurrent requests. Existing systems maintain two host memory pools for distributed prefix caching and decoding-local offloading. Separate storage and control duplicate KV, discard reusable generated states, and leave scheduling with incomplete information about KV placement and available capacity. We present MonoKV, a SuperPOD-native unified KVCache pool across prefill and decode workers. It exploits the fabric's low cross-node access latency to make shared host memory practical on the decode critical path. Its data management unifies prefix reuse and sparse retrieval over shared pages and promotes full decode-generated pages in place for reuse. Two-tier metadata separates global prefix indexing from per-node physical mappings, keeping router coordination off the per-step decode path. Building on these mappings, a device-driven engine manages HBM caching and gathers sparse KV directly within static execution graphs. The unified control plane uses the same global metadata to coordinate routing and placement by locality, capacity, and load, deferring decode assignment until prefill completes. We implement MonoKV atop SGLang on an Ascend 910C SuperPOD. On two multi-turn workloads under identical hardware and memory budgets, MonoKV retains up to 2.13x as much unique primary KV and achieves up to 2.90x the output throughput of Mooncake combined with HiSparse, while reducing mean time to first token by up to 71.5%.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Chengru Yang, Yinhe Chen, Youhui Bai, Ning Zhao, Chengjie Tang, Xingye You, Yuhang Wang, Zewen Jin, Guoyu Wang, Biao Wang, Pengcheng Wang, Chen Sun, Xia Zhu, Zhe Chen, Cheng Li
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
