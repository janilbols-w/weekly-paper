---
title: "KV Cache Compression Composes in Stored Memory but Not in Peak: An Empirical Study of Quantization and Token Eviction on Edge Hardware"
description: "The key-value (KV) cache is the primary memory bottleneck in autoregressive LLM inference, and two compression families address it: quantization (reducing per-entry bit-width) and token eviction (removing less important entries)."
---

**评分：49/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.46622) · [PDF](https://arxiv.org/pdf/2612.46622)

## 一句话摘要

The key-value (KV) cache is the primary memory bottleneck in autoregressive LLM inference, and two compression families address it: quantization (reducing per-entry bit-width) and token eviction (removing less important entries).

## 为什么值得关注

待编辑增强。

## 摘要原文

The key-value (KV) cache is the primary memory bottleneck in autoregressive LLM inference, and two compression families address it: quantization (reducing per-entry bit-width) and token eviction (removing less important entries). Their savings are widely assumed to compose. We test that assumption on four open-weight models spanning two KV head counts and three layer counts - Llama 3.1-8B, Mistral-7B, Qwen3-8B and GLM-4-9B - measuring peak memory and throughput on all four and output quality on two, on Apple M1 Max with MLX. Our central methodological finding is that a compression ratio must be measured rather than inferred from bit-width. The 3-bit quantizer we evaluate is credited with ~5x stored compression; measured, the implementation available to us achieves 1.12-1.78x, and most of what its cache holds is a Johnson-Lindenstrauss sketch the runtime never reads. Its own byte accounting raised an exception on every call, so nothing could have caught this. We release the tool that measures what a cache stores and what it allocates. Substantively, token eviction reduces peak memory by up to 40% at 4K context, but that saving falls to 17% on GLM-4's 2-KV-head geometry and reverses at short contexts. Eviction's quality cost is steeply budget-dependent: at a 64-token budget both evictors drive GSM8K to 0.0%, while at the 256-token budget our memory results use, no difference from baseline is resolvable on Llama and Mistral loses a measurable 19-21 points on GSM8K. Finally, the two families compose in stored memory (29.56x at 4K) but not in peak memory, where a cache doing both is 6% worse than eviction alone - once eviction has run, the tokens quantization would have compressed best are already gone.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Seongwoo Choi
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
