---
title: "Making Heterogeneity Count: Agentic Design-Space Exploration for AI and HPC Systems"
description: "AI-HPC systems increasingly integrate diverse accelerators, including GPUs, SRAM-based dataflow processors, wafer-scale engines, and RISC-V accelerators, connected through vendor-specific scale-up links and competing scale-out networks."
---

**评分：45/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.39325) · [PDF](https://arxiv.org/pdf/2612.39325)

## 一句话摘要

AI-HPC systems increasingly integrate diverse accelerators, including GPUs, SRAM-based dataflow processors, wafer-scale engines, and RISC-V accelerators, connected through vendor-specific scale-up links and competing scale-out networks.

## 为什么值得关注

待编辑增强。

## 摘要原文

AI-HPC systems increasingly integrate diverse accelerators, including GPUs, SRAM-based dataflow processors, wafer-scale engines, and RISC-V accelerators, connected through vendor-specific scale-up links and competing scale-out networks. However, when does such heterogeneity improve performance under an equal-power budget, and how sensitive are conclusions to modeling fidelity? We develop a constraint-aware analytical evaluator that captures vendor-specific connectivity restrictions, inter-partition transfer costs, resource sharing across serving phases, latency targets, and wafer-scale decoding performance calibrated against published measurements. Our results show modeling fidelity can fundamentally change architectural conclusions. The estimated same-generation advantage of the best heterogeneous configuration drops from 34% under a simplified evaluator to just 1.3% under the full model. Similarly, a previously reported 1.93x result decreases to 1.70x, below the 1.72x achieved by a homogeneous B200 platform. Benefits of heterogeneity are workload-dependent. Pairing an FP64 GPU solver with a wafer-scale surrogate accelerates coupled AI+HPC workloads by 1.5-2.8x, while combining GPU prefill with wafer-scale decoding improves LLM serving by 1-4%. In contrast, training and FP64-intensive kernels perform best on homogeneous systems using their most suitable accelerator. Sensitivity analysis identifies per-layer wafer-scale decoding latency as critical: large wafer-scale partitions can deliver 19% gain or incur 10% loss. Across 118 LLM agent runs and three stochastic baselines, strong planners identify configurations within 1% of the homogeneous optimum in fewer than 50 evaluations, matching Bayesian optimization, while weaker planners terminate prematurely. These findings highlight the importance of workload-aware, constraint-aware modeling for evaluating heterogeneous AI-HPC architectures.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Kashyap Manjusha, Murali Emani
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
