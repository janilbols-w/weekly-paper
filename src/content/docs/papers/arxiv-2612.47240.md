---
title: "Dory2.0 4B: A Looped Language Model That Teaches Itself"
description: "We present Dory2.0, a 4B-parameter looped language model whose accuracy improves with the number of loops per token."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.47240) · [PDF](https://arxiv.org/pdf/2612.47240)

## 一句话摘要

We present Dory2.0, a 4B-parameter looped language model whose accuracy improves with the number of loops per token.

## 为什么值得关注

待编辑增强。

## 摘要原文

We present Dory2.0, a 4B-parameter looped language model whose accuracy improves with the number of loops per token. Dory2.0 is a hybrid model that combines Gated DeltaProduct and attention layers and applies a shared recurrent block one to four times, allowing a single checkpoint to serve multiple inference compute budgets without adding parameters. Its looping mechanism includes an adaptive-delta update that learns how far each token's hidden state moves in each loop, and loop conditioning that tells the recurrent block its position within the requested loop count. We also introduce depth distillation, a post-training stage in which the model at more loops serves as a teacher for itself at fewer loops, improving the average score at every loop count, with the largest gain at one loop. Across 13 benchmarks, increasing the loop count from one to four raises Dory2.0's average score from 43.3 to 58.6, on par with a model that has almost 9x as many total parameters, while reducing output length by 44%. To improve inference efficiency, we apply last-loop KV caching, which keeps attention KV memory at its one-loop size, and self-speculative decoding, which achieves up to 1.78x the decode throughput of standard four-loop decoding using the same checkpoint. We release Dory2.0 weights in BF16, NVFP4, and GGUF formats.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Faisal Ladhak, Shantanu Acharya, Adi Renduchintala, Brian Chmiel, Santiago Akle Serano, Simeng Sun, Krishna C Puvvada, Boris Ginsburg
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
