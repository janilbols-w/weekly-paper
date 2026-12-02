---
title: "HBFWeave: Coordinating DRAM and High Bandwidth Flash for Sparse LLM Inference"
description: "Long-context sparse attention reduces computation and read traffic, but the full KV cache must still be stored."
---

**评分：38/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2611.39751) · [PDF](https://arxiv.org/pdf/2611.39751)

## 一句话摘要

Long-context sparse attention reduces computation and read traffic, but the full KV cache must still be stored.

## 为什么值得关注

待编辑增强。

## 摘要原文

Long-context sparse attention reduces computation and read traffic, but the full KV cache must still be stored. High-bandwidth Flash (HBF) provides the needed capacity, but irregular sparse KV accesses can waste data in Flash page reads and cause plane imbalance. Continuous KV writes can stall reads during Flash program and stress endurance. To address these challenges, we present HBFWeave, a mixed DRAM-HBF system. It replaces a few Flash dies with DRAM to cache frequently reused KV pages while retaining most Flash capacity and read bandwidth. HBFWeave uses reuse-aware admission to reduce Flash reads within this cache budget and ready-plane scheduling to serve residual misses without waiting behind busy planes. Read-prioritized program waves and request-grouped blocks further limit write interference and garbage-collection (GC) copying. Across four sparse models and 16 workloads, HBFWeave achieves an average throughput speedup of 2.65$\times$ and P50/P90 TPOT speedups of 2.55$\times$/3.81$\times$ over HBF-only.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Tenghao Zhao, Shuzhang Zhong, HongKai Liao, Zizhuo Fu, Tongbin Zhao, Yifan Zhou, Weikai Xu, Meng Li
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
