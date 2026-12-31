---
title: "Moodist: GPU Collectives as CPU-Driven Compiled Plans"
description: "Modern deep learning workloads in large-scale pre-training and reinforcement learning (RL) are sharded over large GPU clusters with high-performance network fabrics."
---

**评分：46/100** · LLM 高效推理 > Runtime 与内存效率 > Kernel 与算子融合

[论文原文](https://arxiv.org/abs/2612.45769) · [PDF](https://arxiv.org/pdf/2612.45769)

## 一句话摘要

Modern deep learning workloads in large-scale pre-training and reinforcement learning (RL) are sharded over large GPU clusters with high-performance network fabrics.

## 为什么值得关注

待编辑增强。

## 摘要原文

Modern deep learning workloads in large-scale pre-training and reinforcement learning (RL) are sharded over large GPU clusters with high-performance network fabrics. Communication remains a significant contributor to overall training overhead even with considerable attention paid to optimizing both software and hardware. High-performance computing (HPC) primitives for data transfer between accelerators are typically provided by collective communications libraries, which implement an established set of operations. We introduce moodist, a collective communications library that competes with and often outperforms leading libraries for NVIDIA GPUs. moodist uses zero-copy, CPU-driven orchestration, rail-aligned hierarchical collectives, compiled plans with on-the-fly kernel generation, and a lightweight runtime that can plan and execute communication via efficient coroutines. On GB300, moodist achieves geometric-mean speedups of 1.44-1.98x over NCCL's fastest mode per configuration, up to 4.98x, and transfers a 671B-parameter model in 0.5 s, 32x faster than PyTorch DTensor. moodist is open source and available for use at https://github.com/facebookresearch/moodist.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 8 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kernel generation
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Vegard Mella, Thu Ngoc Le, Jacob Kahn
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/facebookresearch/moodist](https://github.com/facebookresearch/moodist)
- 阅读深度：metadata
