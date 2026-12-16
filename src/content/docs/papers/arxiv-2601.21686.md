---
title: "AfterMath: KV Cache Compression Is More Than Attention Reconstruction"
description: "Long sequences enlarge the key value (KV) cache in large language models (LLMs)."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2601.21686) · [PDF](https://arxiv.org/pdf/2601.21686)

## 一句话摘要

Long sequences enlarge the key value (KV) cache in large language models (LLMs).

## 为什么值得关注

待编辑增强。

## 摘要原文

Long sequences enlarge the key value (KV) cache in large language models (LLMs). Each decoding step reads this growing history. Leading low-rank methods reduce this cost by approximating the key and value projections. The resulting errors can propagate beyond attention through the residual connections and MLP. We introduce AfterMath, a post-training framework that reconstructs the output of each original decoder block. We use the same reconstruction loss to fit the compressed attention parameters at fixed ranks and decide which block updates to keep. Across five models from the Qwen3, Llama-3, and Phi-4 families, spanning different sizes and attention configurations, AfterMath lowers perplexity relative to the best state-of-the-art algorithm, PALU, on WikiText-2 and C4 at every tested budget. At half the cache, Qwen3-14B WikiText-2 perplexity is reduced from $21.90$ to $10.16$. On Qwen3-8B at $70\%$ retention, fitting the decoder block's output lowers perplexity on both datasets compared with attention-output fitting under the same initialization, optimization budget, and acceptance rule. On RULER at 32K tokens, Qwen3-32B at $70\%$ retention nearly matches the full-cache average ($89.82$ vs. $89.85$), gaining $6.17$ points over PALU.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Luca Benfenati, Matteo Risso, Michele Magno, Andrea Vannozzi, Ahmet Caner Y\"uz\"ug\"uler, Lukas Cavigelli, Daniele Jahier Pagliari, Alessio Burrello
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
