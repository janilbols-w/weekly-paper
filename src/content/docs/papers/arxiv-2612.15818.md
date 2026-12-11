---
title: "Healing Unlocks Deep Cross-Layer KV Cache Compression"
description: "Key-value (KV) caching allows an autoregressive language model to generate tokens without recomputing its context, but the cache grows linearly with sequence length, so that GPU memory becomes the bottleneck."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](http://arxiv.org/abs/2612.15818v1) · [PDF](https://arxiv.org/pdf/2612.15818v1)

## 一句话摘要

Key-value (KV) caching allows an autoregressive language model to generate tokens without recomputing its context, but the cache grows linearly with sequence length, so that GPU memory becomes the bottleneck.

## 为什么值得关注

待编辑增强。

## 摘要原文

Key-value (KV) caching allows an autoregressive language model to generate tokens without recomputing its context, but the cache grows linearly with sequence length, so that GPU memory becomes the bottleneck. Existing compression methods rely on token eviction, quantization, system-level paging, or low-rank and cross-layer sharing, but those that share a compact representation across layers have so far been reported only up to 20x compression (without token eviction). Here we overcome this limit by storing a single compact latent vector per token for each block of 16 consecutive layers. Lightweight linear encoders and decoders map each block's keys and values into this shared latent space and reconstruct individual layers on the fly, so that the full cache is never materialized during inference. These maps are trained offline, once per model, by healing, that is, by distilling the output logits and hidden states obtained with the exact cache while the model weights are kept frozen. On LongBench, three models retain 97.7% of their average score at 27x compression and 96.9% at 47x. Llama-3.1-8B and Mistral-7B keep at least as much of their score at 47x as the strongest prior method reports at 20x, and Qwen2.5-7B does so at 27x with a longer healing recipe. With a cheap per-context correction, a long-context model answers retrieval queries over one and two million tokens with no measurable loss. However, generation is 1.6 to 2.3 times slower, and multi-document search loses 3 to 14 points of accuracy at 30x compression and above.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Denys Ruban, Sukhbinder Singh, Román Orús
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
