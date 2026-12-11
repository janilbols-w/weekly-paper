---
title: "LoopSeer: Budgeted Forest Verification for Looped Mixture-of-Experts Language Models"
description: "Looped Mixture-of-Experts (Looped MoE) models scale test-time reasoning by iterating a shared sparse core, yet decoding remains bottlenecked by expert memory bandwidth as each pass loads every expert activated across candidate tokens."
---

**评分：47/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.10513) · [PDF](https://arxiv.org/pdf/2612.10513)

## 一句话摘要

Looped Mixture-of-Experts (Looped MoE) models scale test-time reasoning by iterating a shared sparse core, yet decoding remains bottlenecked by expert memory bandwidth as each pass loads every expert activated across candidate tokens.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped Mixture-of-Experts (Looped MoE) models scale test-time reasoning by iterating a shared sparse core, yet decoding remains bottlenecked by expert memory bandwidth as each pass loads every expert activated across candidate tokens. We introduce LoopSeer, a lossless, training-free speculative decoding framework addressing three obstacles. First, it aligns drafter feature extraction layers to matching prelude, core, and coda stages across loop counts. Second, since wide draft trees stall once expert loading cost outweighs the gain from extra accepted tokens, it locks a hardware-matched budget and allocates slots globally across requests by survival score. Third, it verifies all passes synchronously using causal short convolution windows along each token's root-to-node path, preventing sibling corruption in flat buffers. Across two Inkling 2 Mini family checkpoints on 4 reasoning and coding benchmarks, LoopSeer delivers up to 2.37x single-request speedup with an external drafter, over twofold native speedup with zero external weights, and 1.47x to 2.22x batched speedup up to 1,837 tok/s with top dynamic throughput.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 16 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Muhan Xiao, Shijian Li
- 发布：2026-12-07；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
