---
title: "Making Self-Drafting Fast on a Hybrid Model: A Study of Uno on Qwen3.8-27B"
description: "Speculative decoding speeds up a large language model (LLM) by letting a drafter propose several tokens that the model then verifies in one pass."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.33910) · [PDF](https://arxiv.org/pdf/2612.33910)

## 一句话摘要

Speculative decoding speeds up a large language model (LLM) by letting a drafter propose several tokens that the model then verifies in one pass.

## 为什么值得关注

待编辑增强。

## 摘要原文

Speculative decoding speeds up a large language model (LLM) by letting a drafter propose several tokens that the model then verifies in one pass. Uno trains low-rank adapters (LoRA) so that the model drafts its own future tokens without a separate drafter, and it was demonstrated on a dense 8B model with full attention layers. Hybrid models with a mixture of attention and recurrent layers are now widely used. However, their recurrent state breaks the training of Uno, which relies on attention masks. We take Uno-style self-drafting to Qwen3.8-27B, a hybrid model with 48 Gated DeltaNet (GDN) and 16 attention layers. Our hybrid-aware trainer handles the recurrent state of the GDN layers and trains 24 times as fast as a per-block loop. Our serving path in vLLM verifies the GDN layers without storing a state for every drafted token. By training only its adapters, with one pass over 2 billion tokens, our full-depth drafter reaches a higher acceptance length than DFlash2. At the same block size, it commits 13% more tokens per round, because it gets the first draft token right in 98.9% of rounds against 83.1%. To make it cheap to serve, we cut it to half depth with a learned linear map, merge its adapters into the weights and run it in low precision. We call this drafter Uno-Half. On one H200 with one request, greedy decoding and thinking on, Uno-Half is 9.6% faster than DFlash2 as released and 3.6 times as fast as autoregressive (AR) decoding. With more concurrent requests, Uno-Half's lead over DFlash2 as released disappears. Our profile of the draft pass shows why. The 32 layers of Uno-Half read four times as many weights as the 5 layers of DFlash2, and every layer adds a cost beyond reading its weights.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: low precision
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Li Wan, Wentao Lu, Jesse Clark
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
