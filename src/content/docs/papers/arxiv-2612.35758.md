---
title: "Just-in-Time Speculative Decoding"
description: "Speculative decoding accelerates generation from large language models (LLMs) by using a draft model that iteratively proposes continuations that can be verified in parallel by the target model."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.35758) · [PDF](https://arxiv.org/pdf/2612.35758)

## 一句话摘要

Speculative decoding accelerates generation from large language models (LLMs) by using a draft model that iteratively proposes continuations that can be verified in parallel by the target model.

## 为什么值得关注

待编辑增强。

## 摘要原文

Speculative decoding accelerates generation from large language models (LLMs) by using a draft model that iteratively proposes continuations that can be verified in parallel by the target model. State-of-the-art draft models are trained offline for a specific target model. In this work, we introduce just-in-time speculative decoding, a novel approach to accelerate generation where the draft model is learned online during generation. Our method fits a kernel regression model on hidden representations of the target LLM. After each verification step, our draft model can be updated efficiently using the exact closed-form solution of the online training objective. Our approach requires no offline training and can be applied to any target model off-the-shelf. On seven LLMs from $0.6$B to $70$B parameters, our method speeds up generation by $2.0\times$ to $2.7\times$, outperforming other training-free methods while being competitive with trained draft models.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 7 |
| rigor | 5 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: draft model, speculative decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ayoub Hammal, Pierre Zweigenbaum, Caio Corro
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
