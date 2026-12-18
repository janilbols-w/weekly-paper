---
title: "CP-KV Sharding: Breaking the KV Capacity Wall in Context Parallelism for Long-Context LLM Serving"
description: "Context Parallelism (CP) accelerates long-context MoE+MLA+DSA prefill by up to 2.26x at 128K by partitioning O(S^2) Indexer queries across ranks, but native CP replicates persistent KV caches across all N_cp ranks, creating cascading three-tier redundancy across GPU HBM (L1), Host HiCache (L2), and Prefill-to-Decode (P->D) transfer."
---

**评分：45/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.26616) · [PDF](https://arxiv.org/pdf/2612.26616)

## 一句话摘要

Context Parallelism (CP) accelerates long-context MoE+MLA+DSA prefill by up to 2.26x at 128K by partitioning O(S^2) Indexer queries across ranks, but native CP replicates persistent KV caches across all N_cp ranks, creating cascading three-tier redundancy across GPU HBM (L1), Host HiCache (L2), and Prefill-to-Decode (P->D) transfer.

## 为什么值得关注

待编辑增强。

## 摘要原文

Context Parallelism (CP) accelerates long-context MoE+MLA+DSA prefill by up to 2.26x at 128K by partitioning O(S^2) Indexer queries across ranks, but native CP replicates persistent KV caches across all N_cp ranks, creating cascading three-tier redundancy across GPU HBM (L1), Host HiCache (L2), and Prefill-to-Decode (P->D) transfer. Prior sequence and remote-tier sharding omit global-view DSA prefill prefetching and in-engine L1/L2 folding, while SGLang Layer-split broadcasts each layer's full allocated KV pool regardless of sequence length and lacks Pipeline Parallelism (PP) and simultaneous HiCache+MTP support. We present CP-KV Sharding, a page-orthogonal persistent KV sharding design for CP serving. Using consensus-free block striping (B=16), it unifies MLA latent KV, DSA index_k, and MTP draft states without modifying radix prefix trees or global layer indices. Rank-regularized zero-permute assembly, dynamic scratch, and dual-stream layer-ahead prefetching keep intra-CP traffic proportional to active prefix length while hiding AllGather latency behind intra-node NVLink compute up to 128K. Because sharding is orthogonal to layers, CP-KV Sharding folds Host HiCache by 1/N_cp, aligns staged P->D transfer with local ownership, and runs natively with PP and HiCache+MTP. On production GLM-5.3 deployments, CP-KV Sharding expands HBM capacity by 6.68x (TP8+CP8) and 3.30x (TP4xPP2+CP4, capacity-verified) and quadruples nominal L1+L2 capacity under CP4. On 256K-512K NIAH, it cuts L1 TTFT by 2.28-2.43x and L2 TTFT by up to 42.3% over Layer-split, outperforming it on all cold misses. On multi-turn sessions, it raises SLA concurrency by 3.5x and peak output throughput by 2.14x while sustaining a 98.66% warm hit rate over an all-CP P->D Native+HiCache baseline.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Hao Yin, Yichen Wang, Fangyong Jin, Hanrui Zhang, Junping Zhao
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
