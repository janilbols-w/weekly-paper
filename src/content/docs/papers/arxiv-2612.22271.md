---
title: "Plan Before You Deploy: Simulating KV-Cache Management in LLM Serving"
description: "Large language model (LLM) serving deployments jointly involve scheduling, parallelism, KV cache management, and speculation, with optimal settings sensitive to workload, hardware, and HBM KV spilling."
---

**评分：52/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.22271) · [PDF](https://arxiv.org/pdf/2612.22271)

## 一句话摘要

Large language model (LLM) serving deployments jointly involve scheduling, parallelism, KV cache management, and speculation, with optimal settings sensitive to workload, hardware, and HBM KV spilling.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model (LLM) serving deployments jointly involve scheduling, parallelism, KV cache management, and speculation, with optimal settings sensitive to workload, hardware, and HBM KV spilling. Empirical tuning demands long-term dedicated cluster reservations, while existing simulators suffer from fundamental computation-model mismatches: operator-level methods sum isolated operator latencies even though production engines fuse kernels into CUDA graph launches, and coarse-grained serving simulators neglect cross-tier KV data movement. We introduce TierSim, a KV-cache-native execution simulator that treats cache state as core execution state instead of a naive bandwidth term. TierSim models individual cache blocks as first-class objects aligned to recorded CUDA graph timelines, tracks blocks via versioned handles, orchestrates block migration across contended memory tiers with standardized primitives, synchronizes compute stages through hyperedge barriers over required blocks, and maintains an address-stability invariant distinguishing when block relocation invalidates captured graphs versus when a virtual-memory-decoupled runtime preserves graph validity. Prefill and decode timings are sourced from traces of fused kernel launches, guaranteeing shape-level matching between simulated and measured step latency. TierSim integrates continuous batching, expert parallelism, analytical pipeline scheduling, prefill-decode disaggregation with KV transfer, multi-tier caching over HBM, DRAM, and SSD, and speculative decoding inside one unified simulation loop. Evaluated on Ampere and Hopper GPUs, TierSim delivers superior request latency prediction accuracy relative to prior simulators. Further, TierSim recovers the exhaustively optimal serving configuration with vastly lower search cost. We plan to release the simulator, experiment scripts, and profiling data after publication.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 7 |
| rigor | 11 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache, kv-cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Sheng Xiang, Zihe Wei, Longbin Lai, Dawei Cheng, Zhengping Qian, Ying Zhang
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
