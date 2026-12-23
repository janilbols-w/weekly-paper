---
title: "Matrix Multiplier Unit Based on LUTRAM Memory-Distributed Systolic Arrays on FPGAs"
description: "Systolic arrays have gained renewed relevance driven by the computational demands of modern deep learning workloads, where matrix operations represent a dominant bottleneck."
---

**评分：48/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.33878) · [PDF](https://arxiv.org/pdf/2612.33878)

## 一句话摘要

Systolic arrays have gained renewed relevance driven by the computational demands of modern deep learning workloads, where matrix operations represent a dominant bottleneck.

## 为什么值得关注

待编辑增强。

## 摘要原文

Systolic arrays have gained renewed relevance driven by the computational demands of modern deep learning workloads, where matrix operations represent a dominant bottleneck. This work proposes the design and optimization of a matrix multiplication accelerator based on a systolic array, evaluated on an AMD Kria KV260 FPGA platform. This work uses High-Level Synthesis with Vitis HLS 2023.2 for rapid architectural exploration at the Register-Transfer Level. Starting from an open-source baseline design, four incremental optimizations are systematically evaluated: matrix tiling for scalability, array partitioning for memory hierarchy control, shift-register memory bindings to remove BRAM-induced pipeline stalls, and transfer-loop restructuring with direct accumulation to achieve single-cycle initiation intervals. The final design targets $32{\times}32$ matrix tiles and achieves a latency of 6.9--9.7~$\mu$s at 83\% DSP and 33\% LUT utilization. When normalized by output count, the optimized architecture delivers a $1.5{\times}$--$2.1{\times}$ improvement in throughput over the baseline, while sustaining the larger $32{\times}32$ problem size within on-chip resource limits.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 15 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jhon Gait\'an Aguilar, Paulo C. Cordero Villalobos, Fabi\'an A. Picado Garc\'ia, Luis G. Le\'on-Vega, Jorge Castro-God\'inez
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
