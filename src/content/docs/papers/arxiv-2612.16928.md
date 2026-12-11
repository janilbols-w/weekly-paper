---
title: "Dual-Column Tensor Parallelism for MoE Inference"
description: "Mixture-of-experts (MoE) layers account for a substantial fraction of large language model (LLM) inference latency and are distributed across multiple GPUs."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > MoE 路由与专家优化

[论文原文](http://arxiv.org/abs/2612.16928v1) · [PDF](https://arxiv.org/pdf/2612.16928v1)

## 一句话摘要

Mixture-of-experts (MoE) layers account for a substantial fraction of large language model (LLM) inference latency and are distributed across multiple GPUs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Mixture-of-experts (MoE) layers account for a substantial fraction of large language model (LLM) inference latency and are distributed across multiple GPUs. Existing deployments typically partition MoE weights using either tensor parallelism (TP) for small batches or expert parallelism (EP) for larger batches, each trading off GEMM efficiency, load balance, or communication overlap. We present DualCol TP, a tensor-parallel layout that partitions both the up- and down-projections along their output (column) dimensions. It preserves the full contraction dimension of both projections to sustain high GEMM efficiency, places communication where it can overlap with computation, and is inherently load-balanced. Under the HY4 inference configuration with FP4 weights and activations, DualCol TP performs strongly across batch sizes in decode, running the MoE layer up to 1.4x faster than a reference EP implementation and up to 2.0x faster than classic TP, yielding up to 1.11x higher end-to-end decode throughput than the EP baseline. Together, these results make DualCol TP a strong alternative to both EP and classic TP for MoE inference.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: moe inference
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Guancheng Du, Qize Yang, Yuqing Yang, Fangcheng Tang, Jie Hu
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
