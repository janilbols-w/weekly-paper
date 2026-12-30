---
title: "Batch-Invariant LLM Serving by Fixing the Reduction Order in GPU Kernels"
description: "Large language model (LLM) inference serving systems adapt GPU kernels to batch size for performance."
---

**评分：42/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.41668) · [PDF](https://arxiv.org/pdf/2612.41668)

## 一句话摘要

Large language model (LLM) inference serving systems adapt GPU kernels to batch size for performance.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model (LLM) inference serving systems adapt GPU kernels to batch size for performance. These choices can change floating-point reduction orders, causing identical prompts to produce different outputs across batch sizes and positions. This batch variance undermines reproducibility and stability during both inference and training. In this paper, we present Goyo, a system that ensures batch invariance when serving an LLM, i.e., the same outputs for the same input prompts irrespective of the batch size. While existing systems achieve batch invariance by sacrificing performance, Goyo ensures batch invariance with only small overheads over batch-variant state-of-the-art serving systems. Goyo achieves batch invariance by fixing numerical reduction orders while retaining fast GPU kernel execution. It has an offline phase that selects the maximum number of reduction splits from small batch sizes and runtime kernels that use this maximum split count for higher batch sizes, thus ensuring the same reduction order for all batch sizes. It provides efficient batch-invariant kernels for three important operations: Generalized Matrix Multiplication, Attention, and AllReduce, which collectively account for most of the end-to-end execution time. In our evaluation on NVIDIA H200 GPUs and Qwen3 models, Goyo produced bitwise-identical token outputs across all evaluated batch sizes while retaining at least 89% of vLLM's inference throughput. In an fp8 reinforcement-learning post-training scenario, Goyo ensures that there are no mismatches between training and rollout inference, achieving quality comparable to bf16 with 3% faster training.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Seongyeon Park, Sebastian Burckhardt, Tyler Sorensen, Jinho Lee, Abhinav Jangda
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
