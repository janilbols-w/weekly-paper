---
title: "Loop2Vec: Depth-Recurrent LLMs as Reasoning Retrievers"
description: "LLM-based retrievers still struggle with reasoning-intensive retrieval."
---

**评分：40/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.07682) · [PDF](https://arxiv.org/pdf/2612.07682)

## 一句话摘要

LLM-based retrievers still struggle with reasoning-intensive retrieval.

## 为什么值得关注

待编辑增强。

## 摘要原文

LLM-based retrievers still struggle with reasoning-intensive retrieval. Recent embedders address this by generating a few continuous thinking tokens before forming the embedding, laying the reasoning out along the sequence. Depth-recurrent, or looped, LLMs add computation in depth: they apply a shared block of layers several times, refining the hidden state of every token with each pass. We ask whether this loop can serve as the reasoning computation of an embedding model. To answer it, we introduce Loop2Vec, which converts looped LLMs into retrievers with two recipes: contrastive training alone, and with added trace distillation, which distills reasoning traces into the loop passes following LaSER. Under contrastive conversion, all four looped LLMs become retrievers in the range of conventional LLM-based ones, and on the three pretrained to recur, the loop survives conversion and contributes a large share of the score. On two of them (Ouro and HRM), trace distillation adds a gain, as it does for thinking tokens. Tested within one model (Ouro), loop passes and thinking tokens perform on par, and combining them adds nothing. Unlike thinking tokens, however, loop passes no longer benefit from reasoning-expanded queries. On BRIGHT, Ouro-1.4B converted with Loop2Vec performs on par with the state-of-the-art LaSER at 4B and 8B parameters with 3.70-5.34x less GPU memory, at 8-33% lower throughput. Pretrained loops thus show the potential to carry the reasoning computation of retrievers.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jakob Sturm, Altin Azizi, Andre Luckow, Georg Groh
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
