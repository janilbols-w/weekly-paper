---
title: "EDMA: An On-device Dynamic Neural Network Mapping Engine for Extreme-edge Accelerators"
description: "Current deployment frameworks for extreme-edge hardware accelerators generate mapping schedules tailored to fixed Deep Neural Network (DNN) architectures and input dimensions."
---

**评分：45/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.23110) · [PDF](https://arxiv.org/pdf/2612.23110)

## 一句话摘要

Current deployment frameworks for extreme-edge hardware accelerators generate mapping schedules tailored to fixed Deep Neural Network (DNN) architectures and input dimensions.

## 为什么值得关注

待编辑增强。

## 摘要原文

Current deployment frameworks for extreme-edge hardware accelerators generate mapping schedules tailored to fixed Deep Neural Network (DNN) architectures and input dimensions. Unfortunately, these approaches cannot support the runtime computational variability of emerging adaptive AI applications, where tensor shapes and operator parameters change dynamically. To address this challenge, we present Edge Dynamic Mapper (EDMA), a lightweight on-device mapping engine that generates execution schedules for dynamic DNN operators on extreme-edge accelerators. Given runtime tensor dimensions, EDMA first determines a memory-feasible main tile with a throughput-driven greedy search guided by a learned cost model, occupying only \SI{116}{\byte} of memory. In a second stage, the engine optimizes tile order to maximize data reuse and minimize memory transfers. We evaluate EDMA on an extreme-edge platform comprising an 8-core RISC-V accelerator with \SI{256}{\kilo \byte} of scratchpad memory. Across convolutional workloads, EDMA identifies schedules with throughput comparable to exhaustive and state-of-the-art search methods while requiring $6$--$12\times$ fewer schedule evaluations. On end-to-end dynamic DNN inference, it outperforms state-of-the-art dynamic mappers by $1.65$--$5.81\times$ while remaining within $10.9\%$ of static deployments, incurring only $4.3\%$ runtime overhead.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Davide Nadalini, Manuele Rusci
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
