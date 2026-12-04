---
title: "SMART-Sharding: Scaling Per-tensor Sharding Search in LLM Training with Symbolic Dynamic Programming"
description: "Distributed training of frontier large language models partitions weights and activations across thousands of chips, with sharding decisions dictating communication costs and training efficiency under strict memory limits."
---

**评分：38/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.02689) · [PDF](https://arxiv.org/pdf/2612.02689)

## 一句话摘要

Distributed training of frontier large language models partitions weights and activations across thousands of chips, with sharding decisions dictating communication costs and training efficiency under strict memory limits.

## 为什么值得关注

待编辑增强。

## 摘要原文

Distributed training of frontier large language models partitions weights and activations across thousands of chips, with sharding decisions dictating communication costs and training efficiency under strict memory limits. Conventional frameworks bind network axes to static parallelism roles (e.g., FSDP, TP, EP) across a layer, excluding potentially faster partitioning strategies. We present SMART-Sharding, an automated framework that makes cluster-scale per-tensor sharding search tractable. SMART-Sharding compiles local roofline formulas into reusable symbolic cost tables and executes memory-aware dynamic programming to find the minimum-time feasible plan without enumerating complete plans. On a modeled 32,768-chip TPU cluster, SMART-Sharding builds these cost tables once in 206 seconds, then searches $2.1 \times 10^{34}$ candidates per 3D-torus topology in a median of 92 seconds on CPUs. Across five frontier MoE models, it achieves predicted per-layer speedups of 1.22-1.78$\times$ over the best conventional strategies and identifies feasible plans on topologies where conventional approaches fail.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distributed training
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Kimia Noorbakhsh, Samuel Kushnir, Kavya Sreedhar, Suvinay Subramanian, Mohammad Alizadeh
- 发布：2026-12-01；更新：2026-12-03
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
