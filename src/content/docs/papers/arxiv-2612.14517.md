---
title: "Armint: Efficient INT8 Transformer Training on LineShine's Many-Core Armv9 CPUs"
description: "The Armv9-based LX2 CPUs in the LineShine supercomputer accelerate INT8 matrix operations, but system support for coordinating quantized computation, hierarchical memory, and distributed updates remains limited."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.14517) · [PDF](https://arxiv.org/pdf/2612.14517)

## 一句话摘要

The Armv9-based LX2 CPUs in the LineShine supercomputer accelerate INT8 matrix operations, but system support for coordinating quantized computation, hierarchical memory, and distributed updates remains limited.

## 为什么值得关注

待编辑增强。

## 摘要原文

The Armv9-based LX2 CPUs in the LineShine supercomputer accelerate INT8 matrix operations, but system support for coordinating quantized computation, hierarchical memory, and distributed updates remains limited. We present Armint, an INT8 Transformer training system for Armv9 CPUs. It fuses matrix multiplication on the Scalable Matrix Extension (SME) with blockwise dequantization. Its runtime dynamically places tensors across HBM and DDR based on tensor lifetimes and access patterns. It pipelines gradient synchronization, parameter updates, and INT8 weight distribution across parameter groups. Across three Transformer models, Armint achieves single-die training speedups of 4.37--5.17$\times$ over FP32 and 1.98--2.55$\times$ over BF16 and maintains training quality comparable to FP32.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int8, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zheng Zhou, Xiyong Wu, Jinxiao Zhang, Yunpu Xu, Xiongchuan Tan, Xihan Huang, Haohuan Fu
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
