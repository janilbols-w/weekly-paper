---
title: "QiMeng-KernelAgent: Closing the Feedback-Action Loop for High-Performance Kernel Generation"
description: "High-performance GPU kernels are critical to modern AI systems, yet their development traditionally requires substantial hardware expertise."
---

**评分：48/100** · LLM 高效推理 > Runtime 与内存效率 > Kernel 与算子融合

[论文原文](https://arxiv.org/abs/2612.18369) · [PDF](https://arxiv.org/pdf/2612.18369)

## 一句话摘要

High-performance GPU kernels are critical to modern AI systems, yet their development traditionally requires substantial hardware expertise.

## 为什么值得关注

待编辑增强。

## 摘要原文

High-performance GPU kernels are critical to modern AI systems, yet their development traditionally requires substantial hardware expertise. Recent large language model (LLM) agents can generate, validate, and optimize kernels using runtime and profiling feedback, but performance optimization remains token-intensive and often falls far short of expert practice. We find that the central bottleneck is a broken feedback-action loop: hardware profiles expose execution symptoms but do not provide a reliable causal mapping to bottlenecks or actionable program revisions. Consequently, existing agents largely perform black-box trial-and-error over an enormous, coupled CUDA optimization space, leading to redundant iterations and high token consumption. We propose QiMeng-KernelAgent, a dual-layer closed-loop framework that aligns performance feedback with targeted optimization actions. Its upper layer introduces PlanDSL, a domain-specific language that explicitly represents parallel decomposition, dataflow, and pipeline structure in a unified hardware-execution space. A Formal Performance Analyzer deterministically models data movement, computation, resource utilization, and pipeline overlap, enabling agents to diagnose structural bottlenecks and iteratively refine execution plans. Its lower layer freezes the optimized PlanDSL program and reliably lowers it into efficient CUDA implementations while preserving freedom for hardware-specific realization. Across kernels from FlashInferBench and KernelBench on NVIDIA A800 and H100 GPUs, QiMeng-KernelAgent achieves geometric-mean speedups of up to 5.24x over expert libraries and outperforms the strongest kernel agents by up to 2.64x. On a DSA kernel optimization task, QiMeng-KernelAgent reduces token consumption by 87.9% while delivering 1.62x the speedup of the strongest baseline.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kernel generation, kernel optimization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Wenyi Li, Shaohui Peng, Jiangwei Liu, Rulan Ai, Yuanbo Wen, Pucheng Dang, Qi Guo, Yunji Chen, Ling Li
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
