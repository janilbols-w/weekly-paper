---
title: "LoopSlice-CIM: Cross-Loop Incremental Compute-in-Memory for Looped LLMs"
description: "Deploying reasoning-capable large language models (LLMs) at the edge demands compact parameter counts."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.38614) · [PDF](https://arxiv.org/pdf/2612.38614)

## 一句话摘要

Deploying reasoning-capable large language models (LLMs) at the edge demands compact parameter counts.

## 为什么值得关注

待编辑增强。

## 摘要原文

Deploying reasoning-capable large language models (LLMs) at the edge demands compact parameter counts. Looped LLMs reduce model size by reusing one shared block across 3-32 passes per token, with deeper loops scaling multi-step reasoning without adding weights. Because each pass applies the same weights to refine one token's hidden state, looped LLMs exhibit high weight reuse and cross-loop correlation suited to digital compute-in-memory (CIM) acceleration. On edge SRAM-CIM chips, however, on-chip storage cannot hold a 0.6B-3.5B shared block; during batch-1 decoding in this weight-streamed regime, intermediate projections evict one another, forcing off-chip DDR4 weight reads and 96 B macro reprogramming on every pass. We propose LoopSlice-CIM, an incremental streamed-CIM architecture that exploits cross-loop state evolution to combine column activation deltas and 4-bit low-bit response reuse on one W8 DDR4 layout and a shared front end. For deep-loop models with converging states, its joint (column-and-bit) mode cuts 32-loop Huginn-3.5B request latency by 35.7% and decode latency by 40.1% over dense W8 CIM, while outperforming bit-only reuse in both latency and energy. On shallow-loop models (Ouro, ARLoop, Huginn-M) with larger state jumps, the same hardware falls back to bit-exact column slicing with zero quantization error. In Nangate45 at 200 MHz, the shared front end cuts synthesis area by 43.7% and fits post-route within the original area budget. We further analyze how write-port expansion and 32-row page boundaries constrain streamed-CIM speedup, and show that a 512 KiB history buffer captures most full-history gains.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 13 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Junyi Chen
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
