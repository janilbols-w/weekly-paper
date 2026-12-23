---
title: "Asymmetric 3D Cross-Layer Autoencoders with Transcendental-Free Companding for Low-Compute LLM Weight Compression"
description: "Compressing Large Language Model (LLM) weights with a single shared neural autoencoder offers a lightweight, data-free alternative to calibration-dependent PTQ and per-layer vector codebooks."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.23087) · [PDF](https://arxiv.org/pdf/2612.23087)

## 一句话摘要

Compressing Large Language Model (LLM) weights with a single shared neural autoencoder offers a lightweight, data-free alternative to calibration-dependent PTQ and per-layer vector codebooks.

## 为什么值得关注

待编辑增强。

## 摘要原文

Compressing Large Language Model (LLM) weights with a single shared neural autoencoder offers a lightweight, data-free alternative to calibration-dependent PTQ and per-layer vector codebooks. However, conventional weight autoencoders face two practical barriers: continuous dimensionality-reducing bottlenecks hit an information-theoretic 3.01 dB SNR ceiling on locally high-entropy weight matrices, and standard dense MLP or Conv2d/ConvTranspose2d decoders require tens to hundreds of MACs per reconstructed weight, exceeding dequantization cost in microscaling formats such as MXFP4/MXFP6. We study two calibration-free 3D weight autoencoder approaches for LLM compression: (1) cross-layer fusion (3D-AE) and (2) intra-layer weight folding (3D-Fold). Both encode quantized integer latents (int8, int4, 3-bit, 2-bit) with one FP16 scale per 64-element slice (4.25 BPW at 4 bits, matching g=64 PTQ and MXFP4 or 4.125 BPW at g=128). Without any identity residual shortcut or Hadamard transform, a 1,280-parameter offline MLP encoder maps 4-element micro-blocks into companded latents, while online decoding applies an odd quadratic de-compander followed by a full-rank 4x4 float4 linear projection requiring only 5.0 MACs/weight and zero transcendental or LUT operations. Across six LLMs at 4.25 BPW, both 3D approaches achieve +1.09-1.76 dB higher weight SNR than MXFP4 (19.66-20.47 dB compared to 18.57-18.76 dB) and outperform MXFP4 in WikiText-2 perplexity on Qwen2.5-0.5B (14.994 compared to 15.547), Qwen2.5-1.5B (9.813 compared to 10.008), SmolLM2-1.7B (10.256 compared to 11.324), and Qwen2.5-3B (8.387 compared to 8.476). Prototype PyTorch-integrated ARM NEON (arm64) and Apple Metal GPU kernels achieve 6.18x-8.03x and 10.99x-13.75x decode speedups over eager PyTorch execution with 9.31x10^(-10) max error.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int4, int8, microscaling, quantized
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Harsh Kumar
- 发布：2026-12-16；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
