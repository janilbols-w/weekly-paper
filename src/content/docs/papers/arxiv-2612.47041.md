---
title: "ZeroLattice: Running a 95B Language Model at 2M Context on a Single 32 GB RTX 5090"
description: "Mistral 5 Nano is a 95.2B-parameter language model that needs 58 GB in native 4-bit precision--nearly twice the 32 GB memory of a consumer RTX 5090."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.47041) · [PDF](https://arxiv.org/pdf/2612.47041)

## 一句话摘要

Mistral 5 Nano is a 95.2B-parameter language model that needs 58 GB in native 4-bit precision--nearly twice the 32 GB memory of a consumer RTX 5090.

## 为什么值得关注

待编辑增强。

## 摘要原文

Mistral 5 Nano is a 95.2B-parameter language model that needs 58 GB in native 4-bit precision--nearly twice the 32 GB memory of a consumer RTX 5090. Spilling weights to system RAM collapses speed to 3.3 tok/s. Yet shrinking the routed Mixture-of-Experts weights alone misses the bigger problem: 87.7% of the bytes read per token are non-MoE, while Python overhead, KV-cache growth, and recurrent-state rollback keep the GPU waiting. We present ZeroLattice, a standalone C++20 and CUDA engine that keeps the entire 95B model inside 32 GB of VRAM with zero host weight offload under a locked 420 W power cap. It combines mixed-precision compression with two-stream execution, fast vocabulary screening, 2-bit sparse KV compression backed by Linux hugepage and NVMe tiers, and a compressed speculative drafter with exact recurrent rollback. On stock clocks, ZeroLattice reaches 320-333 tok/s raw decode (1.58-1.64x vs. llama.cpp), 10k tok/s prefill, 1,830 tok/s bit-exact code edits, and 2M-token single-GPU context residency. Across public benchmarks it scores 93.33% on AIME 2025, 89.33% on LiveCodeBench v6, resolves 39/50 first-pass (41/50 post-retry) on SWE-bench Verified faster than llama.cpp, and completes 3,382 zero-error requests in a 25-minute soak. We release the open v1.0.0 engine, kernels, weights, and reproducible benchmarks.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 3 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Chafik Moucharaf, Ashish Gupta, Prayush Adhikari
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
