---
title: "Pipelining the Loop Lattice: Exact Block-Speculative Decoding for Looped Language Models"
description: "Looped language models apply the same layers repeatedly to each token."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.33353) · [PDF](https://arxiv.org/pdf/2612.33353)

## 一句话摘要

Looped language models apply the same layers repeatedly to each token.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped language models apply the same layers repeatedly to each token. Block drafters accelerate generation, but drafting pauses while deeper loops verify a window of tokens. On Ouro-1.4B, simply overlapping these stages reduces throughput by 14% relative to a four-block schedule. A single mistake can invalidate work on several later blocks. We present LoopLattice, a decoder that pipelines existing block drafters without retraining. The drafter reads the deepest available key and value at each prefix position. Intermediate stages correct tentative tokens, and a confidence gate decides when the first stage should override the draft. Only the final stage commits tokens in order, preserving greedy autoregressive decoding in exact arithmetic. Across seven tasks on an H100, LoopLattice improves single-request throughput over the fastest LoopMax rule per task by 16% on Ouro-1.4B and 26% on Ouro-2.6B in the same engine. Under load, a controller chooses between pipelined and round-based decoding by estimating how many tokens each schedule commits per pass and how long each pass takes.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Runguo Li, Zixiang Ni
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
