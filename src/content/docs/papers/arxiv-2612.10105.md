---
title: "GALA: Global Amortized Latent Attention for KV Cache Compression"
description: "Key-value (KV) cache memory dominates long-context LLM inference, and looped models amplify this cost by caching separate states across recurrent passes."
---

**评分：47/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.10105) · [PDF](https://arxiv.org/pdf/2612.10105)

## 一句话摘要

Key-value (KV) cache memory dominates long-context LLM inference, and looped models amplify this cost by caching separate states across recurrent passes.

## 为什么值得关注

待编辑增强。

## 摘要原文

Key-value (KV) cache memory dominates long-context LLM inference, and looped models amplify this cost by caching separate states across recurrent passes. Independent per-layer compression ignores cross-visit redundancy and degrades sharply under tight budgets. We propose Global Amortized Latent Attention (GALA), encoding one shared global base at the first full-attention visit paired with compact, FP8 quantization-conditioned stage residuals across all visits. On a 26.40B looped MoE backbone with all 176 quantized expert tensors frozen, GALA adds 0.060% bottleneck parameters (0.091% total trained) to cut full-attention FP8 KV payload 8.0x to 2.25 KiB/tok with zero re-quantization. In a matched 390M-token pilot, GALA exceeds a 6.0x loop-local variant by +0.81 pp at 25% less KV; after scaled distillation and KL-anchored post-training, it retains 99.1% six-benchmark accuracy (-0.71 pp), recovers 84.38% matched BFCL v3 tool calling, and matches uncompressed generation (80.0% GSM8K, 98.0% SecQA-Gen) when additionally adapting 0.027% unquantized BF16 MoE gates.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Guang Yang, Fengchen Liu
- 发布：2026-12-06；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
