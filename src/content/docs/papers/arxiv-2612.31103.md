---
title: "Joint Runtime Optimization of Expert Count and Precision for Efficient On-Device MoE Inference"
description: "Mixture-of-Experts (MoE) models offer high model capacity with relatively low computation per token, making them attractive for on-device large language model inference."
---

**评分：53/100** · LLM 高效推理 > 模型与算法效率 > MoE 路由与专家优化

[论文原文](https://arxiv.org/abs/2612.31103) · [PDF](https://arxiv.org/pdf/2612.31103)

## 一句话摘要

Mixture-of-Experts (MoE) models offer high model capacity with relatively low computation per token, making them attractive for on-device large language model inference.

## 为什么值得关注

待编辑增强。

## 摘要原文

Mixture-of-Experts (MoE) models offer high model capacity with relatively low computation per token, making them attractive for on-device large language model inference. However, their large memory footprint necessitates expert offloading on memory-constrained devices, where storage I/O remains a major bottleneck despite caching and prefetching. Existing approaches reduce expert weight demand through expert skipping and mixed-precision quantization, but largely leave the input-dependent trade-off between expert count and precision underexplored at runtime. We present an on-device MoE inference system that jointly optimizes expert count and per-expert precision for each token and MoE layer under a shared average bit budget. Our system employs calibration-aware error prediction to evaluate candidate configurations without executing their experts, and combines phase-aware sensitivity estimation with online budget control to adaptively allocate bits across tokens and layers. Experiments with Qwen3-30B-A3B on Jetson Orin Nano and Google Pixel 11 demonstrate 2.45-4.15x decoding speedups and reduces decoding energy per token by 49.9-73.8% compared with uniform 4-bit quantization, while limiting average accuracy loss to 1.31-3.02 percentage points relative to BF16. Compared with dynamic precision allocation using empirically optimized fixed expert counts, our approach achieves 2.52-5.20 percentage points higher average accuracy across four benchmarks at matched bit budgets and faster inference at comparable accuracy. Compared with MoE-APEX, a recent state-of-the-art expert offloading system with adaptive expert precision and skipping, our system achieves an average decoding speedup of 2.25x across both devices with only a 1.44 percentage point reduction in generation benchmark accuracy.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: expert offloading, moe inference
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Changjo Lee, Suhwan Kim, Myeonggyun Han
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
