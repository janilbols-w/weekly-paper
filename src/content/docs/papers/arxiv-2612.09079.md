---
title: "LLMGD: Compressing LLMs with Layerwise Geodesic Distances"
description: "Compressing large language models (LLMs) requires knowing which layers can tolerate pruning or reduced precision."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.09079) · [PDF](https://arxiv.org/pdf/2612.09079)

## 一句话摘要

Compressing large language models (LLMs) requires knowing which layers can tolerate pruning or reduced precision.

## 为什么值得关注

待编辑增强。

## 摘要原文

Compressing large language models (LLMs) requires knowing which layers can tolerate pruning or reduced precision. We introduce LLMGD, a layer-sensitivity metric computed from the geometry of the whole calibration population rather than from a statistic of a layer's weights, activations or gradients. A graph is built over all calibration samples at a layer's input and again at its output, each graph is turned into a symmetric positive definite (SPD) precision matrix through a probabilistic graphical model, and the score is the affine-invariant Riemannian distance between the two matrices. We characterize what this distance measures: LLMGD is the $\ell_2$ norm of the log generalized eigenvalues of the two precision matrices, while the $\ell_\infty$ norm of the same vector is the Thompson metric, which equals the log distortion of the two quadratic forms and bounds the layer's node-restricted bi-Lipschitz constant. Applied to a layer's clean and quantized representations, the same identity bounds the geometric damage quantization causes. Against nine layer-sensitivity criteria on 24 models from ten families (1.3B to 32B parameters), including Hessian-trace, Fisher, gradient-based and quantization-aware criteria, LLMGD matches the strongest of them in the number of high-precision layers needed for mixed-precision quantization, using only forward passes through the unquantized model. It also clearly outperforms cosine similarity, giving a 1.34x weight-memory reduction against 1.26x at the same quality target. For layer pruning, blockwise LLMGD yields post-pruning perplexity up to 8x lower than cosine-similarity selection and 17x lower than KL-divergence selection on OPT models. On mathematical reasoning, keeping four LLMGD-selected layers in FP16 recovers most of the accuracy lost to INT4.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int4, quantization, quantized
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Soumen Sikder Shuvo, Jinwen Wu, Zhuo Feng
- 发布：2026-12-05；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
