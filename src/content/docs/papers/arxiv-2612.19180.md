---
title: "CoQMoE-FS: Towards Full-Stack Acceleration of Mixture-of-Experts Vision Transformers on FPGA via Deep Algorithm-Hardware Co-Design"
description: "Mixture-of-Experts Vision Transformers (MoE-ViTs) improve model capacity by sparsely routing tokens to selected experts, but the resulting dynamic token-to-expert assignment introduces irregular workloads that are difficult to execute efficiently on FPGA accelerators."
---

**评分：44/100** · AI 基础设施 > 训练与数据中心基础设施 > 能耗、成本与散热

[论文原文](https://arxiv.org/abs/2612.19180) · [PDF](https://arxiv.org/pdf/2612.19180)

## 一句话摘要

Mixture-of-Experts Vision Transformers (MoE-ViTs) improve model capacity by sparsely routing tokens to selected experts, but the resulting dynamic token-to-expert assignment introduces irregular workloads that are difficult to execute efficiently on FPGA accelerators.

## 为什么值得关注

待编辑增强。

## 摘要原文

Mixture-of-Experts Vision Transformers (MoE-ViTs) improve model capacity by sparsely routing tokens to selected experts, but the resulting dynamic token-to-expert assignment introduces irregular workloads that are difficult to execute efficiently on FPGA accelerators. Existing MoE optimization methods are largely developed for decoder-style Transformers, where expert invocation frequency is closely tied to off-chip loading cost. In contrast, encoder-style MoE-ViTs process tokens in parallel and exhibit a fundamentally different execution pattern, making frequency-driven optimization insufficient for jointly capturing quantization sensitivity and hardware cost. In this paper, we propose CoQMoE-FS, a full-stack FPGA acceleration framework for encoder-style MoE-ViTs. On the algorithm side, we build a reparameterization-based post-training quantization pipeline, introduce an expert-wise hybrid sensitivity metric for mixed-precision expert quantization, and further develop a confidence-aware dynamic Top-1/Top-2 routing policy. On the hardware side, we design an Expert-Centric Scheduling (ECS) strategy with a decoupled accelerator architecture, featuring expert-batched execution, fused streaming attention, and hardware-friendly low-bit execution support. As a complete co-designed system, under the MoE-ViT workload, CoQMoE-FS achieves up to 29.8 GOPS/W on U280 and 38.639 GOPS/W on ZCU102, delivering 1.54x-3.25x higher energy efficiency than GPU baselines and 7.99x over prior accelerators. On top of this full-stack baseline, the mixed-precision and dynamic-routing extensions further reduce the MoE workload by about 30% with less than 5% accuracy degradation. Our implementation will be open-sourced.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: energy efficiency
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jiale Dong, Wenqi Lou, Hao Wu, Zihao Wang, Zhendong Zheng, Teng Wang, Lei Gong, Chao Wang, Xuehai Zhou
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
