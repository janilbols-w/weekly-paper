---
title: "DeltaS: Reading the Gated Linear Attention State for KV Cache Eviction in Streaming Video"
description: "Recent vision-language models (VLMs) increasingly combine linear and full attention to process long contexts efficiently."
---

**评分：48/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2609.27470) · [PDF](https://arxiv.org/pdf/2609.27470)

## 一句话摘要

Recent vision-language models (VLMs) increasingly combine linear and full attention to process long contexts efficiently.

## 为什么值得关注

待编辑增强。

## 摘要原文

Recent vision-language models (VLMs) increasingly combine linear and full attention to process long contexts efficiently. The recurrent state of linear attention has a fixed size, but the full-attention key-value (KV) cache grows with the video stream, requiring eviction under limited memory. Alongside existing retention criteria based on position, attention, and key-value representations, hybrid backbones offer another source of information: a recurrent state that accumulates past context. How much a new chunk changes this state may indicate what it adds beyond past context. We propose DeltaS, a query-agnostic, training-free KV retention method for hybrid VLMs using Gated DeltaNet (GDN) or Kimi Delta Attention (KDA). DeltaS scores each chunk by its normalized net state change $\Delta S$ and prioritizes the KV entries of higher-scoring chunks. By reusing states already computed by the backbone, it requires no additional forward pass or attention computation; on Qwen3.5-9B, signal computation takes only 1.9% of the chunk forward-pass time. Across three hybrid backbones, five long-video benchmarks, and two KV budgets, DeltaS achieves the highest average accuracy among the compared query-agnostic, bounded-memory methods in every backbone-budget setting. On LVBench, which contains the longest videos, it outperforms the strongest bounded-memory baseline by 1.6-5.0 percentage points. Further analysis indicates that $\Delta S$ responds to previously processed context and favors retaining answer evidence. These results show that recurrent state change is an effective signal for KV retention in hybrid VLMs. Code is available at https://github.com/MaumAI-Company/DeltaS.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Taeyoun Kwon, Seungjin Kim, Hyeonyu Kim, Moon Hwan Kim
- 发布：2026-09-23；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/MaumAI-Company/DeltaS](https://github.com/MaumAI-Company/DeltaS)
- 阅读深度：metadata
