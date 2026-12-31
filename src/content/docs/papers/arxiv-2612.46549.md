---
title: "Tandem: A Unified-Memory Dual-Engine Inference System for MiniMax-H3-Image on AMD Ryzen AI MAX+ 395"
description: "We present Tandem, a from-scratch inference system for the Comfy-Org W8A8 ConvRot quantized MiniMax-H3-Image diffusion transformer on the AMD Ryzen AI MAX+ 395 (40-CU RDNA 3.5 iGPU, 32-AIE XDNA 2 NPU, 128 GB unified memory)."
---

**评分：47/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.46549) · [PDF](https://arxiv.org/pdf/2612.46549)

## 一句话摘要

We present Tandem, a from-scratch inference system for the Comfy-Org W8A8 ConvRot quantized MiniMax-H3-Image diffusion transformer on the AMD Ryzen AI MAX+ 395 (40-CU RDNA 3.5 iGPU, 32-AIE XDNA 2 NPU, 128 GB unified memory).

## 为什么值得关注

待编辑增强。

## 摘要原文

We present Tandem, a from-scratch inference system for the Comfy-Org W8A8 ConvRot quantized MiniMax-H3-Image diffusion transformer on the AMD Ryzen AI MAX+ 395 (40-CU RDNA 3.5 iGPU, 32-AIE XDNA 2 NPU, 128 GB unified memory). The 50-block DiT's four linear projections and the 50-layer pruned Qwen3-VL text encoder use int8 weights and int8 activations with 256-way Hadamard rotation and per-channel scales; attention, elementwise operations, and the VAE stay bf16 (the VAE stores fp16 weights); DiT+TE occupy 48.1 GB. We do not evaluate bf16, and quality is compared only against SGLang int8 on the same weights. Tandem co-designs (i) a 256-byte-aligned safetensors pack mapped with mmap and hipHostRegister, (ii) int8 GEMM and raw-WMMA bf16 attention on the iGPU, (iii) a resident-B/streaming-B int8 GEMM on the NPU emitting raw int32 accumulators, and (iv) an N-split dual-engine scheduler with a shared XRT userptr output buffer and a single-rounding iGPU consumer that makes dual and iGPU-only outputs bit-identical for any activation scale. On $2048^2$, 6-step generation over a 5-prompt subset (15 cold starts/engine), Tandem reduces cold-start wall time from 135.53 s (SGLang int8) to 30.28 s (4.48x), denoise from 35.83 s to 26.76 s (1.34x), and VAE from 3.67 s to 1.60 s (2.29x). At $1024^2$, cold-start wall drops from 111.31 s to 8.94 s (12.46x, load-dominated), denoise from 24.55 s to 6.81 s (3.60x cold-start; 8.33 s steady-state in a reused-process diagnostic, 1.22x), and VAE from 0.75 s to 0.33 s (2.26x). Matched-latent comparisons against SGLang int8 give 29.42 dB PSNR (SSIM 0.966, LPIPS 0.035) on the $2048^2$ lighthouse prompt and 20.64/22.10 dB mean over a 5-prompt subset at $1024^2$/$2048^2$; Tandem is bit-reproducible and dual/iGPU-only parity is exact. We also report a 20-prompt matrix, cross-shape microbenchmarks, ablations, negative results, and a source-available artifact package.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 10 |
| reproducibility | 4 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int8, quantized
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Di Hu, Yige Xue, Xinwei Zheng, Shan Yang
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
