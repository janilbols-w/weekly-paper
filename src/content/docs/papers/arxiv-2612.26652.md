---
title: "The Calibration Forward Is Part of the Artifact: Build Nondeterminism and Calibration-Execution Sensitivity in Weight-Only LLM Quantization"
description: "Weight-only post-training quantization (PTQ) is usually treated as a deterministic map from base model, calibration data, and hyperparameters to a quantized checkpoint."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.26652) · [PDF](https://arxiv.org/pdf/2612.26652)

## 一句话摘要

Weight-only post-training quantization (PTQ) is usually treated as a deterministic map from base model, calibration data, and hyperparameters to a quantized checkpoint.

## 为什么值得关注

待编辑增强。

## 摘要原文

Weight-only post-training quantization (PTQ) is usually treated as a deterministic map from base model, calibration data, and hyperparameters to a quantized checkpoint. We show that the artifact is also a function of how its calibration forward pass executes. On Llama-3.1-8B-Instruct with GPTQ W4A16 under the default PyTorch SDPA dispatch, heterogeneous-length calibration samples select cuDNN attention kernels whose outputs are not bitwise reproducible across processes. Two builds differ in 221 of 224 packed tensors; six fixed-order rebuilds span .20-.80 on 130K single-needle retrieval (A4/A5 .78 vs .20, exact McNemar p=4.18e-7), while 32-document PPL spans only 0.012 (3.527-3.539; BF16 3.409). The same divergence appears on a non-passcode 130K variable-tracking task (n=100; A4 3.56/5 vs A5 1.15/5, p=1.4e-6), while deterministic pairs produce 100/100 identical outputs. Bitwise reproducibility does not remove execution sensitivity: paired uniform-length calibrations give 4K a 48-point lead over 16K under default dispatch and a 4-point deficit under flash-only (interaction +0.52, 95% CI [0.38,0.66]), and held-out calibration streams vary fixed rules substantially. We report an assembled role-routed hybrid (RRF-GPTQ) and preliminary joint-build single-needle results in the paper; we propose a protocol treating calibration execution, backend, and calibration stream as part of the artifact recipe.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 5 |
| reproducibility | 4 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Chunyang Zhao
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
