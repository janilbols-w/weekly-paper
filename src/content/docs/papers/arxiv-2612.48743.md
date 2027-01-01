---
title: "GGUFlash: An Inference Engine for Fast, Lossless Speculative Decoding of Quantized GGUF LLMs"
description: "Quantized GGUF checkpoints are widely used to deploy open-weight large language models (LLMs), yet single-stream autoregressive decoding remains memory-bandwidth-bound by per-token weight reads."
---

**评分：47/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.48743) · [PDF](https://arxiv.org/pdf/2612.48743)

## 一句话摘要

Quantized GGUF checkpoints are widely used to deploy open-weight large language models (LLMs), yet single-stream autoregressive decoding remains memory-bandwidth-bound by per-token weight reads.

## 为什么值得关注

待编辑增强。

## 摘要原文

Quantized GGUF checkpoints are widely used to deploy open-weight large language models (LLMs), yet single-stream autoregressive decoding remains memory-bandwidth-bound by per-token weight reads. Speculative decoding amortizes this cost across candidate blocks, but on modern hybrid architectures, parallel multi-row verification can alter floating-point reductions and corrupt in-place recurrent states upon draft rejection, silently changing outputs. To address this limitation, we present GGUFlash, an open-source CUDA inference engine for fast and strictly lossless speculative decoding on GGUF models. GGUFlash combines load-time INT8 tensor-core weight repacking with row-invariant reductions, position-keyed sampling, and tape-and-fold recurrent state rollback across dense, Gated DeltaNet hybrid, and Mixture-of-Experts (MoE) architectures. Evaluations on NVIDIA H100 show that GGUFlash outperforms plain llama.cpp by 2.96-6.21x, llama.cpp with native DFlash(2) by 1.29-1.88x, and llama.cpp long-prompt prefill by 2.0-3.8x (2.16-4.40x over its own plain decoder), with 100% token-identical outputs. GGUFlash is available on GitHub and PyPI.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int8, quantized
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Chi Liu, Xin Chen, Yuchuan Weng, Srinivasan Manoharan
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
