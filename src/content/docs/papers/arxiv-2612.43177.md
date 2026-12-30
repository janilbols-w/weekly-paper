---
title: "Bits Are Cheap, Dimensions Are Not: Compression Hurts Language Models by Erasing Their Own Signal"
description: "Compressing language-model representations, whether by quantization or dimensionality reduction, is standardly guided by mean squared error (MSE)."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.43177) · [PDF](https://arxiv.org/pdf/2612.43177)

## 一句话摘要

Compressing language-model representations, whether by quantization or dimensionality reduction, is standardly guided by mean squared error (MSE).

## 为什么值得关注

待编辑增强。

## 摘要原文

Compressing language-model representations, whether by quantization or dimensionality reduction, is standardly guided by mean squared error (MSE). Yet MSE fails to predict functional harm: scaling up a 1-bit Lloyd-Max quantized hidden state increases MSE by 16% while cutting output KL divergence by up to 48%, and at matched per-token MSE, dropping principal components inflicts 5.5-11.7x more damage than random noise. We show that compression error splits orthogonally into signal erasure (attenuation of the token's own state, $-ax$) and uncorrelated noise ($n$). Language models tolerate noise far better than erasure, unifying precision and rank on one axis: 3-bit quantization is 3% erasure, 1-bit is 36%, and dropping a dimension is 100%. Across 23 compressors, five LLMs, three depths, and two domains (460 settings), a synthetic perturbation copying only subspace erasure and noise energy reproduces output KL within $1.5\times$ in 96% of cases (vs. 36% for error magnitude alone) and predicts scaling direction in 15/15 settings, with sparse autoencoders marking its boundary. In gated MLPs, 76-91% of this excess damage flows through the ~20% of downstream neurons active per token, and the erasure penalty holds across 19 LLMs (0.4B-15B). For sub-2-bit KV caches, penalizing dropped blocks and rescaling attenuated values raises pooled GSM8K and HumanEval accuracy from 28.3% to 48.4% at 1 bit and from 52.9% to 63.0% at 1.5 bits (vs. 67.5% uncompressed).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization, quantized
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yingwei Song, Kelly Peng, Huanrui Yang
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
