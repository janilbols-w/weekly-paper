---
title: "Beyond Global Thresholds: Token-Level Calibrated Adaptive Parallel Decoding for Diffusion Language Models"
description: "Diffusion language models (DLMs) are a promising alternative to autoregressive models because they can generate multiple tokens in parallel."
---

**评分：46/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.41959) · [PDF](https://arxiv.org/pdf/2612.41959)

## 一句话摘要

Diffusion language models (DLMs) are a promising alternative to autoregressive models because they can generate multiple tokens in parallel.

## 为什么值得关注

待编辑增强。

## 摘要原文

Diffusion language models (DLMs) are a promising alternative to autoregressive models because they can generate multiple tokens in parallel. However, they remain slow in practice because inference requires many denoising steps. Recent methods accelerate inference by using a fixed confidence threshold to decide which tokens can be decoded in parallel. Such methods implicitly treat confidence as having the same meaning across different predicted tokens. In this work, we show that different tokens exhibit substantially different final-consistency rates even at similar confidence levels, revealing systematic token-dependent variation in the confidence-stability relationship. Based on this observation, we propose TokEn-Level caLibrated Adaptive Parallel Decoding (TELL), which estimates a separate confidence threshold for each token from offline denoising traces. During inference, these thresholds are used through a simple token-level lookup to guide adaptive parallel decoding without additional training, neural components, or model forward passes. Experiments on mathematical reasoning and code-generation tasks show that TELL improves the speed-quality trade-off over fixed-threshold baselines while maintaining comparable task performance. Overall, our results demonstrate the effectiveness of calibrating confidence thresholds at the token level for efficient diffusion language model inference. Code is available at https://github.com/duterscmy/TELL

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: parallel decoding
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Mingyu Cao, Liang He, Lingfei Qian, Yan Wang, Da Li, Xilu Wang, Lu Yin
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/duterscmy/TELL](https://github.com/duterscmy/TELL)
- 阅读深度：metadata
