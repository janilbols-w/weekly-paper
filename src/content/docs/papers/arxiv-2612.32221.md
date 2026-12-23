---
title: "MirrorQuant: Learnable Householder Rotations for Low-Bit LLM Quantization"
description: "Orthogonal rotations have become an effective technique for low-bit LLM quantization by expressing hidden representations in more quantization-friendly bases."
---

**评分：48/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.32221) · [PDF](https://arxiv.org/pdf/2612.32221)

## 一句话摘要

Orthogonal rotations have become an effective technique for low-bit LLM quantization by expressing hidden representations in more quantization-friendly bases.

## 为什么值得关注

待编辑增强。

## 摘要原文

Orthogonal rotations have become an effective technique for low-bit LLM quantization by expressing hidden representations in more quantization-friendly bases. However, existing approaches predominantly parameterize learned rotations as dense matrices, incurring quadratic learned state and costly optimization. Their deployment efficiency largely depends on foldability: at non-foldable interfaces, dense rotations must remain on the inference path, with both quadratic storage and computation of the rotation dimension. To overcome these limitations, we propose MirrorQuant, a unified framework for efficient and learnable rotations across Transformer interfaces. MirrorQuant parameterizes learned rotations using short chains of Householder reflections, a construction that preserves exact orthogonality, reduces the learned state to linear in the rotation dimension for fixed chain depth, and enables learnable log-linear online execution without materializing dense rotation matrices. We further introduce projection-guided learning, which complements representation reconstruction by penalizing quantization distortion after the immediate downstream linear projection. Experiments across 23 matched settings spanning model families, scales, and low-bit configurations demonstrate accuracy and efficiency gains. MirrorQuant improves 0-shot$_9$ accuracy over DartQuant in every setting, with gains up to 1.81%, while its online rotation reduces prefill latency by 29.6% relative to a dense implementation. Code is available at https://github.com/jiawenGuan1/MirrorQuant.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Jiawen Guan, Weikang Meng, Zheng Zhang
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/jiawenGuan1/MirrorQuant](https://github.com/jiawenGuan1/MirrorQuant)
- 阅读深度：metadata
