---
title: "Beyond Fixed Budgets: Efficient KV Cache Eviction via Adaptive Top-p (ATP)"
description: "Large language models accept contexts of hundreds of thousands of tokens, but serving them at that length remains costly: the key-value (KV) cache grows linearly with the input, so memory, not model quality, is often what bounds the context a deployment can afford."
---

**评分：44/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.38937) · [PDF](https://arxiv.org/pdf/2612.38937)

## 一句话摘要

Large language models accept contexts of hundreds of thousands of tokens, but serving them at that length remains costly: the key-value (KV) cache grows linearly with the input, so memory, not model quality, is often what bounds the context a deployment can afford.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models accept contexts of hundreds of thousands of tokens, but serving them at that length remains costly: the key-value (KV) cache grows linearly with the input, so memory, not model quality, is often what bounds the context a deployment can afford. KV cache eviction reduces that cost by retaining only part of the cache, but most methods fix the retained budget, or a cumulative-attention target, before the prompt is seen. We propose using attention statistics produced during prefill as runtime signals for deciding how much each layer should retain. We introduce Adaptive Top-p (ATP), a training-free method that sets a cumulative-mass target for each layer and prompt from two prefill statistics, attention concentration and adjacent-layer stability, and retains tokens up to that target under a hard per-layer capacity cap. Retained cache size thus becomes an output of the prompt. Under a 50% KV cache budget cap, ATP keeps only about 25% of the full KV cache, at an accuracy cost of 0.25 points on RULER at 128K context length on Qwen3-30B-A3B, and on LongBench it stays within one point of full-cache accuracy on all four models evaluated. Its benefit is input-adaptive sizing under a fixed provisioning ceiling: memory a fixed budget would reserve is left unallocated.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yael Baron, Eran Shachar, Shai Rozenberg, Ran Zilberstein, Yonatan Geifman
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
