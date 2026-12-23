---
title: "TriShard: Breaking the KV Capacity Wall in Context Parallelism for Long-Context LLM Serving"
description: "Context Parallelism (CP) accelerates long-context MoE+MLA+DSA prefill by partitioning queries across N_cp ranks to avoid duplicated O(S^2) Indexer scoring."
---

**评分：41/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.26616) · [PDF](https://arxiv.org/pdf/2612.26616)

## 一句话摘要

Context Parallelism (CP) accelerates long-context MoE+MLA+DSA prefill by partitioning queries across N_cp ranks to avoid duplicated O(S^2) Indexer scoring.

## 为什么值得关注

待编辑增强。

## 摘要原文

Context Parallelism (CP) accelerates long-context MoE+MLA+DSA prefill by partitioning queries across N_cp ranks to avoid duplicated O(S^2) Indexer scoring. However, native CP replicates the persistent Key-Value (KV) cache across all ranks, shrinking effective GPU HBM capacity by N_cp, multiplying Host HiCache DRAM by N_cp, and complicating Prefill-to-Decode (P->D) transfer. Within SGLang, Layer-split broadcasts each layer's allocated pool regardless of prompt length and lacks Pipeline Parallelism (PP) and joint HiCache+MTP support, while concurrent upstream KVShard (v0.5.23) adopts page-level sequence sharding. We present TriShard, an independently developed page-orthogonal persistent KV sharding system unifying MLA latent KV, DSA indexer keys K_idx, and MTP draft KV across all three serving tiers under deterministic page/block striping. TriShard pairs shared rank-grouped zero-permute read assembly, dual-stream layer-ahead prefetching, and 1/N_cp Host HiCache folding with configurable dynamic scratch buffering and segmented multi-writer P->D staging, keeping intra-CP traffic proportional to active prefix length while composing with PP and HiCache+MTP. On GLM-5.3, TriShard expands logical HBM capacity by 6.68x (TP8+CP8) and 3.30x (TP4xPP2+CP4, capacity-verified), quadruples nominal L1+L2 capacity under CP4, cuts 256K-512K L1 TTFT by 2.28-2.43x and L2 TTFT by up to 42.3% over Layer-split, and raises tested SLA multi-turn concurrency by 3.5x (2.14x peak SLA output throughput) over all-CP P->D Native+HiCache. Controlled studies alongside SGLang KVShard (v0.5.23) show that configurable dynamic scratch initializes a tight-HBM 1M+MTP+staging prefill pool (1,748,992 logical slots, 95.72 GB KV), while same-build P->D staging toggles at concurrency one cut median TTFT by 22.5%-26.5% (512K L2, 900K L1/L2), 4.2% (512K L1), and 0.8% (900K cold).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Hao Yin, Yichen Wang, Fangyong Jin, Hanrui Zhang, Junping Zhao
- 发布：2026-12-17；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
