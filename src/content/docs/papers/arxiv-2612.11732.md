---
title: "ResRound: Improving Native NVFP4 Training via Sparse Activation Residuals and Activation-Aware Weight Rounding"
description: "Emerging 4-bit GEMM formats such as NVFP4 and MXFP4 provide markedly higher throughput with native hardware support, spurring efforts to close the gap between FP4 and BF16 training using methods like random Hadamard transforms and stochastic rounding."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.11732) · [PDF](https://arxiv.org/pdf/2612.11732)

## 一句话摘要

Emerging 4-bit GEMM formats such as NVFP4 and MXFP4 provide markedly higher throughput with native hardware support, spurring efforts to close the gap between FP4 and BF16 training using methods like random Hadamard transforms and stochastic rounding.

## 为什么值得关注

待编辑增强。

## 摘要原文

Emerging 4-bit GEMM formats such as NVFP4 and MXFP4 provide markedly higher throughput with native hardware support, spurring efforts to close the gap between FP4 and BF16 training using methods like random Hadamard transforms and stochastic rounding. However, current approaches still show an accuracy deficit relative to BF16 when trained with the same token budget. In this paper, through controlled operand-level ablations, we analyze the source of this deficit and identify forward activation and weight quantization as key conditional contributors. In response, we introduce ResRound, which reduces quantization error to obtain better convergence than NVFP4 while maintaining NVFP4-level throughput via three new techniques. First, we leverage sparse activation residuals (SAR) by selecting large mean-centered activation outliers using a two-sided threshold and restoring them as a sparse BF16 residual, thereby reducing forward-pass computation error. Second, we propose activation-aware weight rounding (AWR), which uses sampled quantized activations to adjust specific E2M1 up/down rounding choices while keeping the native NVFP4 scaling factors unchanged. Third, we design a fused kernel that integrates residual selection, activation quantization, sparse BF16 correction, and NVFP4 GEMM into a single operation, minimizing the extra compute cost of SAR and AWR without altering the backward pass graph. On eight NVIDIA Blackwell GPUs, ResRound achieves $1.33\times$/$1.30\times$ the BF16 training throughput on Llama 2 7B/Llama 3.1 8B, while preserving 96.6%/96.3% of the throughput of the state-of-the-art NVFP4 implementation in Transformer Engine (TE-NVFP4). For GPT-2 345M and Llama 1.24B, ResRound recovers 30.7% and 40.0% of the final-5% mean validation-loss gap between TE-NVFP4 and BF16, respectively.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 8 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp4, quantization, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：LuHan Zhang, Xinrui Yang, Shaohuai Shi
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
