---
title: "WIDE: In-Cache Decompression for High-Bandwidth Weight Delivery in LLM Decoding"
description: "Weight compression reduces DRAM traffic but can shift the bandwidth bottleneck to the matrix engine."
---

**评分：42/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.43237) · [PDF](https://arxiv.org/pdf/2612.43237)

## 一句话摘要

Weight compression reduces DRAM traffic but can shift the bandwidth bottleneck to the matrix engine.

## 为什么值得关注

待编辑增强。

## 摘要原文

Weight compression reduces DRAM traffic but can shift the bandwidth bottleneck to the matrix engine. In the two-codebook configuration we study for AQLM-based LLM inference, 128 bits of indices expand into 1,024 bits of FP16 weights. We present WIDE (Weight delivery via In-cache Decompression Engines), a distributed weight delivery engine for heterogeneous computing systems. Four groups of last-level cache banks use bit-parallel digital compute-in-memory (DCIM) to reconstruct weights for a separate matrix accelerator. Each lane starts the addition of two codewords at the SRAM sense interface and propagates carries locally. An offline compiler pairs output rows so that the banks feed two output columns over fixed paths. Only completed outputs need reordering. With a behavioral SRAM interface, the three-stage RTL sustains 64 FP16 weights per cycle, twice the rate of the single-column Vortex lookup-first path. Across five prompt lengths, WIDE outperforms Vortex's automatic schedule in cycle simulations at batch sizes 8-16 and trails it at 1-7. At batch 16 with 1,024 prompt tokens and equal MAC counts, the modeled decode speedups are 1.70x on Llama 2 7B and 1.80x on Mistral 7B. For Llama 2, modeled energy per step falls by 14.04%.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yufei Liu
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
