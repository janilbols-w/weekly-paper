---
title: "A Tile-Based Sparse Grouped-Query Attention Accelerator for Long-Context LLMs"
description: "Grouped-query attention (GQA) reduces LLM KV-cache overhead via KV-head sharing, but conventional head-centric sparse-attention accelerators underutilize cross-head data reuse."
---

**评分：43/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.12722) · [PDF](https://arxiv.org/pdf/2612.12722)

## 一句话摘要

Grouped-query attention (GQA) reduces LLM KV-cache overhead via KV-head sharing, but conventional head-centric sparse-attention accelerators underutilize cross-head data reuse.

## 为什么值得关注

待编辑增强。

## 摘要原文

Grouped-query attention (GQA) reduces LLM KV-cache overhead via KV-head sharing, but conventional head-centric sparse-attention accelerators underutilize cross-head data reuse. We propose THiS: a tile-based hierarchical sparse GQA algorithm and accelerator. Tile-major execution supports independent per-head pruning and on-demand cross-head K reuse. Online-updated attention-score maxima enable in-tile block-level filtering and progressive token pruning. High-bit QK partial sums guide token pruning and are reused for full-score computation, reducing memory traffic and computation. THiS-Acc shares cross-stage computation, memory-access, and pruning-control resources; per-head state management enables efficient tiled execution. THiS achieves 10.91$\times$ speedup and 17.26$\times$ higher energy efficiency over Sanger.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Guowei Zhu
- 发布：2026-12-08；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
