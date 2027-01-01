---
title: "The Precision Trap in Continual Low-Precision Adaptation"
description: "Orthogonal continual learning protects prior tasks by keeping new weight updates orthogonal to a protected activation subspace."
---

**评分：46/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.48059) · [PDF](https://arxiv.org/pdf/2612.48059)

## 一句话摘要

Orthogonal continual learning protects prior tasks by keeping new weight updates orthogonal to a protected activation subspace.

## 为什么值得关注

待编辑增强。

## 摘要原文

Orthogonal continual learning protects prior tasks by keeping new weight updates orthogonal to a protected activation subspace. That guarantee holds before rounding, yet breaks on deployed hardware: on production bf16 and FP8 grids, typical continual updates are tens to hundreds of times smaller than one unit in the last place (ULP). Folding sub-ULP updates onto the base weight grid forces a two-sided precision trap: we prove this tradeoff for coarse rounding rules and confirm it across 858 linear layers from four open-weight language models and on AdamW LoRA updates. Nearest rounding zeroes updates with magnitude below half a grid step at a rate set by a parameter-free curve, whereas unbiased stochastic rounding (SR) preserves the expected update only by jumping to adjacent grid points and injecting variance into the protected subspace. Block-correlated rounding across independent full-rank blocks still leaks error into the protected subspace whenever the block width is at most the subspace rank. Evaluating with fp32 activations removes bf16 activation noise: over 100 synthetic steps, FP8 master exports inflate output Kullback-Leibler (KL) divergence to 9.7-12.4x the unfolded fp32 baseline under SR and up to 15.7x under error feedback or dithering. To escape base-grid folding, we freeze quantized base weights, keep updates in an unfolded fp32 bank of fixed rank, and consolidate tasks via low-rank QR singular value decomposition (QR-SVD). At rank 16, this bank holds protected-subspace leakage near $10^{-15}$, adds ~1.2% serving memory over adapted bf16 linear weights, and preserves continual plasticity (https://github.com/i-svoboda/precision-trap).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp8, quantized
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Igor Svoboda
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/i-svoboda/precision-trap](https://github.com/i-svoboda/precision-trap)
- 阅读深度：metadata
