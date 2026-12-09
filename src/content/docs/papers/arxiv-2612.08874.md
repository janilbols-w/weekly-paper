---
title: "LoopTransX: Lossless Acceleration of Looped Transformer Decoding on Mobile NPUs"
description: "Looped Transformers reduce the memory required for model weights by repeatedly applying the same Transformer blocks, at the cost of increased decoding latency on mobile devices."
---

**评分：49/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.08874) · [PDF](https://arxiv.org/pdf/2612.08874)

## 一句话摘要

Looped Transformers reduce the memory required for model weights by repeatedly applying the same Transformer blocks, at the cost of increased decoding latency on mobile devices.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped Transformers reduce the memory required for model weights by repeatedly applying the same Transformer blocks, at the cost of increased decoding latency on mobile devices. Existing methods reduce this latency by drafting tokens for parallel verification, but sequential dependencies between draft tokens limit the parallel processing capacity of mobile neural processing units (NPUs). Moreover, executing these computations at different loop depths in a single NPU call incurs additional key-value (KV) cache access costs. To address this, we present LoopTransX, a system that losslessly accelerates Looped Transformer decoding on mobile NPUs by increasing parallelism while accounting for loop-specific execution costs. LoopTransX retrieves previously generated tokens and intermediate-loop predictions to draft multiple tokens without successive model predictions. It adaptively defers the remaining loops of confident tokens and computes them later at the same loop depth. We evaluate LoopTransX using three models across four benchmarks on two commodity smartphones. LoopTransX achieves overall speedups of 3.30-5.72x over vanilla autoregressive decoding and 2.22-3.88x over the strongest self-speculative decoding baselines while producing identical token sequences.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 16 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Taehwan Park, Joonha Park, Jaeyun Shim, Seonjin Na, Taesik Gong
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
