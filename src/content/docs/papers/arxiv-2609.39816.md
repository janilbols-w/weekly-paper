---
title: "Beyond Accuracy: Prefix-Invariant Realizations of Low-Precision Fast Matrix Multiplication"
description: "Fast matrix multiplication saves multiplications by adding input blocks before multiplying and canceling cross terms in exact arithmetic."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2609.39816) · [PDF](https://arxiv.org/pdf/2609.39816)

## 一句话摘要

Fast matrix multiplication saves multiplications by adding input blocks before multiplying and canceling cross terms in exact arithmetic.

## 为什么值得关注

待编辑增强。

## 摘要原文

Fast matrix multiplication saves multiplications by adding input blocks before multiplying and canceling cross terms in exact arithmetic. In low-precision LLM inference, tokens across positions and batched requests share linear layers where the attention mask does not apply. Rounding cross-row sums to FP8 leaves residual terms that make earlier tokens or requests depend on later text or other requests, breaking prefix invariance. Standard checks miss this because task accuracy hides answer flips, while classical stability criteria cannot separate algebraically equivalent algorithms with vastly different quantized errors. We prove that forbidding intermediate products from reading later rows eliminates multiplication savings, so prefix invariance must hold at the output. We instead construct prefix-invariant realizations of integer-coefficient fast algorithms by bounding 8-bit inputs so block sums never round, computing products and recombination in exact integer arithmetic, and rescaling after cross terms cancel. This construction guarantees bit-for-bit equality to classical row-wise int8 multiplication at a fixed quantization specification under simple range and grouping conditions, saving block multiplications and making execution choice a pure cost decision. On NVIDIA H20, our kernels beat classical int8, and our SGLang deployment preserves zero cross-request interference with lower long-context loss and 1.2--5.6% higher throughput than stock FP8 across 8B--70B models.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp8, int8, quantization, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Shuxiao Xie, Shuyang Xie, Yuan Cao, Dezhi Ran, Wei Yang, Tao Xie
- 发布：2026-09-30；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
