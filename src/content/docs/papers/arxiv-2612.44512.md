---
title: "QUESO: Storage-Assisted Quantization Error Compensation for On-Device LLM Inference"
description: "On-device large language model (LLM) inference enables low-latency and privacy-preserving computation but faces challenges from limited memory capacity and bandwidth."
---

**评分：47/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.44512) · [PDF](https://arxiv.org/pdf/2612.44512)

## 一句话摘要

On-device large language model (LLM) inference enables low-latency and privacy-preserving computation but faces challenges from limited memory capacity and bandwidth.

## 为什么值得关注

待编辑增强。

## 摘要原文

On-device large language model (LLM) inference enables low-latency and privacy-preserving computation but faces challenges from limited memory capacity and bandwidth. While quantization can fit a model into limited memory, it degrades accuracy at low bit widths. To recover the loss, existing compensation methods keep residuals alongside the quantized weights or fetch them from the host memory of a discrete-GPU system during single-token decoding, but neither suits an edge device with scarce, unified memory. Yet the same device has what these methods leave unused: a storage tier, and slack to read from it whenever multi-token processing, as in speculative decoding and diffusion LLMs, makes decoding less memory-bound. We therefore propose QUESO, the first system to leverage storage devices to compensate for quantization errors: it keeps residuals in storage and prefetches them within the available slack. Specifically, QUESO integrates low-precision residual quantization, adaptive precision selection, and an optimized GPU GEMM kernel. Overall, QUESO recovers much of the accuracy lost to low-bit quantization at minimal throughput cost, about 5% on average under speculative decoding and almost none under block diffusion.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 13 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Seong Hoon Seo, Donghyun Lee, Geonha Lee, Hojoon Kim, Yeonhong Park, Jae W. Lee
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
