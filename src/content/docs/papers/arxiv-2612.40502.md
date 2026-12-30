---
title: "The 2KB Token: Attending Directly to a Shared Cross-Layer KV Cache"
description: "Long-context LLM inference is bottlenecked by the KV cache."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.40502) · [PDF](https://arxiv.org/pdf/2612.40502)

## 一句话摘要

Long-context LLM inference is bottlenecked by the KV cache.

## 为什么值得关注

待编辑增强。

## 摘要原文

Long-context LLM inference is bottlenecked by the KV cache. Storing one token's keys and values in bf16 takes 147 KB on Qwen3-4B (36 layers) and 262 KB on Qwen3-32B (64 layers), so a 24 GB GPU runs out of memory at four concurrent 32k-token sequences on Qwen3-4B (two on Llama-3.1-8B) and a 96 GiB GPU at five on Qwen3-32B. We compress all layers' keys and values of a token 64-128x into a single shared 2 KB int4 code and attend to it directly in a fused CUDA kernel, never unpacking keys or values back to bf16. Each layer reads only a depth-local cyclic slice of the code, reducing logical cache reads by 2.67x relative to bf16. Keeping all model weights frozen, we train the lightweight linear encoder and decoder offline in 2.3-6.4 hours on one GPU by self-distilled KL healing. Across Qwen3-4B, Llama-3.1-8B-Instruct, and 64-layer Qwen3-32B, the same 2 KB token retains 98.8-100.6% of exact bf16 on 8-task LongBench, matches bf16 on 32k RULER needle retrieval (100.0% across all four tasks including 5-hop variable tracking on Qwen3-32B), and composes with SnapKV to reach 1 KB/token (144x) with the two-pass decoder. On one 24 GB L4, decoding beats FlashDecoding bf16 at matched batches (7.9-9.0x faster than reconstructing K/V per layer) and supports 169 simultaneous 32k sequences on Qwen3-4B and 79 on Llama-3.1-8B (2.96x and 7.84x peak throughput). On one 96 GiB RTX PRO 6000 Blackwell (1.8 TB/s), KVBits scales to 1,064 simultaneous 32k sequences (34.05M tokens, 583.0 tok/s, 56.0x batch) on Qwen3-4B and 336 (10.75M tokens, 160.3 tok/s, 84x batch, 2.87x peak throughput) on Qwen3-32B.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Lucian Bicsi
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
