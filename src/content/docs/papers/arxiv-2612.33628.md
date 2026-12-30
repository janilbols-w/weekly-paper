---
title: "Keep What Will Be Read, Merge What Does Not Conflict:Learned KV Cache Compression for Streaming Inference"
description: "When text streams into a language model, its KV cache must be compressed before the question is known."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.33628) · [PDF](https://arxiv.org/pdf/2612.33628)

## 一句话摘要

When text streams into a language model, its KV cache must be compressed before the question is known.

## 为什么值得关注

待编辑增强。

## 摘要原文

When text streams into a language model, its KV cache must be compressed before the question is known. A method must decide which tokens stay exact, which others share an entry, and what this entry holds. We let one prediction steer all three: a small scorer predicts how strongly later queries will read each token. The highest-scored tokens stay exact. The others form conflict groups: tokens share an entry, neighbours or not, unless their contents differ and both will be read. The same prediction weights them inside the entry. On frozen Qwen3-8B and Llama-3.1-8B at 8x compression, KL to the full cache is 51-78% lower than with learned cuts (DMC-style), fixed runs (NCA-style) or learned eviction (KVzap), and no task score is significantly lower. At 16x, our method still recalls more facts than they do at 8x, though its task score is lower. KL stays lower from 4x to 16x and up to 128K tokens. With our scorer and merger in every layout, conflict groups lower KL by 10-26% at 8K tokens and raise retrieval recall by 1.7-11.4 points at 16x. The 8x gains repeat on 760 new questions. Pass rules were fixed in advance; unmet ones are reported.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yanxi Xu
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
