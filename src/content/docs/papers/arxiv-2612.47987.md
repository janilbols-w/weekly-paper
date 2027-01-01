---
title: "GhostCake: Your GPU Doesn't Need the Recurrent State"
description: "High-throughput LLM decoding relies on batching concurrent requests to amortize fixed per-step weight-read and kernel-launch costs."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.47987) · [PDF](https://arxiv.org/pdf/2612.47987)

## 一句话摘要

High-throughput LLM decoding relies on batching concurrent requests to amortize fixed per-step weight-read and kernel-launch costs.

## 为什么值得关注

待编辑增强。

## 摘要原文

High-throughput LLM decoding relies on batching concurrent requests to amortize fixed per-step weight-read and kernel-launch costs. Sparse linear attention improves long-context recall with large per-request state, which can reach gigabytes in Sparse Delta Memory (SDM), while touching few rows per token. Keeping these large states in GPU memory restricts batch size and leaves compute idle, making host memory attractive because each token touches so little state. Yet offloading strategies built for append-only key-value caches face a different tradeoff here: every token modifies old rows in place, touches little data, and runs a model-specific GPU kernel. We present GhostCake, a serving system and compiler that turns host memory into decode concurrency while some states stay on the GPU. All requests share one decode step, and pinned CPU threads update host rows in place, returning output dependencies before deferred writes. A compiler derives this split CPU update directly from each model's compiled GPU kernel, reproducing its bit-level outputs across tiers. On a consumer GPU, offloading lifts our larger SDM model to 4.5x full-GPU decoding throughput and our smaller SDM model to 2.2x. Under random arrivals at a tight token-latency target, a server running the larger SDM model accepts 7.55x queueing goodput.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 16 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory, offloading
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Feiyang Wu, Zhuoran Li, Youwei Zhuo
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
