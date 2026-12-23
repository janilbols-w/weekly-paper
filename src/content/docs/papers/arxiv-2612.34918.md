---
title: "Enabling DRAM- and Energy-Efficient Pipelined Self-Speculative Decoding of Looped Transformers on an Edge GPU"
description: "Single-user large language model (LLM) decoding on edge devices is bottlenecked by small, expensive DRAM, as each token fetches all weights and key-value (KV) cache entries."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.34918) · [PDF](https://arxiv.org/pdf/2612.34918)

## 一句话摘要

Single-user large language model (LLM) decoding on edge devices is bottlenecked by small, expensive DRAM, as each token fetches all weights and key-value (KV) cache entries.

## 为什么值得关注

待编辑增强。

## 摘要原文

Single-user large language model (LLM) decoding on edge devices is bottlenecked by small, expensive DRAM, as each token fetches all weights and key-value (KV) cache entries. Looped transformers reach the reasoning accuracy of larger models with fewer weights by reusing one layer stack in loop iterations (LIs), which recent work pipelines as self-speculative decoding to fetch the weights once for several tokens in parallel. Yet, each LI keeps a separate KV cache, and these caches cause most of the DRAM accesses beyond short contexts and overwhelm the DRAM storage. To curb this, we propose (1) a fine-tuning method that makes existing looped transformers work with one KV cache shared by all LIs. We then adapt three existing techniques to this shared cache. (2) We combine fewer KV bits in early LIs with an early exit, as fewer bits save DRAM accesses only if tokens skip later LIs. (3) We fetch one selected subset of the KV cache for all LIs, not the union of per-LI subsets. (4) Our energy-aware speculation controller runs only the extra draft tokens that save more energy than they add. On a Jetson AGX Thor at 32K context tokens, (1) to (4) reduce the energy per accepted token by 2.0x to 3.5x and the DRAM capacity by 2.4x to 3.1x against the state-of-the-art LoopCache on four looped transformers. They lose only 0.1% to 1.3% mean accuracy on five reasoning and coding tasks against the original BF16 models. We open-source our models and code.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Stef Cuyckens, Robin Geens, Chao Fang, Marian Verhelst
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
