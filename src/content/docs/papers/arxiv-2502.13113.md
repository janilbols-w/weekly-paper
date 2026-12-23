---
title: "Characterizing the Design Space of Heterogeneous and Hierarchical Processors for LLMs"
description: "Large language models (LLMs) consist of a mix of tensor operations with high and low arithmetic intensities (aka reuse)."
---

**评分：50/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2502.13113) · [PDF](https://arxiv.org/pdf/2502.13113)

## 一句话摘要

Large language models (LLMs) consist of a mix of tensor operations with high and low arithmetic intensities (aka reuse).

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) consist of a mix of tensor operations with high and low arithmetic intensities (aka reuse). Hierarchical and/or heterogeneous processors (HHPs) are emerging as a popular way to process workloads with diverse tensor shapes, such as multi-DNN applications and sparse and dense tensor algebra. There are various ways in which HHPs can be conceived, ranging from B100 GPUs, whose SMs integrate tensor cores, to Duplex, which adds an axis of heterogeneity across levels of the memory hierarchy. In this work, we propose HARP, a novel taxonomy to formalize hierarchical and heterogeneous accelerators, and use it to characterize the impact of heterogeneity at various levels of the architecture on LLMs and to expose unexplored architecture configurations. We build Harpness, a wrapper that composes unmodified Timeloop runs to model HHPs, which we validate against a Duplex-like NPU+PIM configuration (within 4% on speedup). We evaluate BERT and seven decoder LLMs (Llama-3.1 8B and 70B, Mistral, Gemma-2, DeepSeek-V3, Kimi-K2 and Mamba-2) on six configurations at equal compute, on-chip buffer capacity and off-chip memory bandwidth, plus a smaller PIM variant. Across the decoders, cross-depth heterogeneity reduces energy by 18-21% and energy-delay product by 13-40% relative to the best homogeneous configuration, and processing-in-memory, which uses the internal bandwidth of the same DRAM, reduces latency by 2.1-4.7x. With a static bandwidth split, allocating most of the memory bandwidth to the low-reuse sub-accelerator further makes cross-depth heterogeneity 1.04-1.35x faster than the best homogeneous configuration.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 8 |
| rigor | 9 |
| practical impact | 16 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Raveesh Garg, Michael Pellauer, Tushar Krishna
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
