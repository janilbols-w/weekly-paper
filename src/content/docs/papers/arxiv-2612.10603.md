---
title: "Compression of Constant Matrix Multiplication with Column-Paired Common Subexpression-based Quantization"
description: "Post-Training Quantization (PTQ) is widely used to reduce the memory and latency cost of Artificial Intelligence (AI) applications."
---

**评分：53/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.10603) · [PDF](https://arxiv.org/pdf/2612.10603)

## 一句话摘要

Post-Training Quantization (PTQ) is widely used to reduce the memory and latency cost of Artificial Intelligence (AI) applications.

## 为什么值得关注

待编辑增强。

## 摘要原文

Post-Training Quantization (PTQ) is widely used to reduce the memory and latency cost of Artificial Intelligence (AI) applications. A common approach is to define a target datatype and quantize the parameters to the target value range. The compression ratio of the model is determined by the selected datatype and cannot be tuned. In this study, a Common Subexpression Elimination (CSE)-based codebook-style quantization method is proposed for the matrix multiplication layers of a model. The constant matrices are quantized to increase the number of common subexpressions, thereby improving the compression ratio. Codebook style allows tuning the compression ratio via two parameters. It offers flexible datatype selection, from unconventional to conventional, for the quantized form. The proposed method achieves similar accuracy compared to Int8 and one of the state-of-the-art data types, NF4, in classification models. But it yields a Mean-Squared Error (MSE) that is 3x lower and a Peak Signal to-Noise Ratio (PSNR) that is 4x higher compared to NF4 for time prediction and image restoration models at similar compression ratios. It also achieves a 77%-87% compression ratio for a 32-bit trained baseline model with less than 1% accuracy loss in the same experiments.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 20 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int8, quantization, quantized
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Emre Bilgili, Arda Yurdakul
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
