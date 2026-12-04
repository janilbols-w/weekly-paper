---
title: "Cost-Aware cHBM-Array Accelerator for LLM Decoding"
description: "Autoregressive decoding of mixture-of-experts (MoE) large language models is predominantly memory-bound due to low arithmetic intensity of attention and MoE layers."
---

**评分：47/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2611.40808) · [PDF](https://arxiv.org/pdf/2611.40808)

## 一句话摘要

Autoregressive decoding of mixture-of-experts (MoE) large language models is predominantly memory-bound due to low arithmetic intensity of attention and MoE layers.

## 为什么值得关注

待编辑增强。

## 摘要原文

Autoregressive decoding of mixture-of-experts (MoE) large language models is predominantly memory-bound due to low arithmetic intensity of attention and MoE layers. Conventional GPU$\unicode{x2013}$HBM architectures face a GPU shoreline bottleneck limiting aggregate memory bandwidth scaling with more HBM stacks. While 3D-stacked near-memory architectures can overcome this bottleneck by vertically integrating compute logic with DRAM, existing designs often incur prohibitive area, power, and packaging overheads from overprovisioning compute and die-to-die (D2D) resources. Resolving these tradeoffs requires an architecture that jointly optimizes performance, physical feasibility, and manufacturing cost. We propose CASCADE, a cost-aware memory-centric accelerator that executes the entire decode phase on an array of low-power, compute-enabled custom HBM (cHBM) chiplets. Through workload-driven design space exploration (DSE), CASCADE co-optimizes compute throughput, D2D bandwidth, and HBM stack height against physical layout and cost constraints, enabling low-cost standard organic-substrate packaging. To efficiently utilize its distributed resources, CASCADE employs two-dimensional parallelism strategies. Because the optimal strategy for CASCADE varies with workload characteristics, we identify the optimal one for each workload through DSE. CASCADE achieves up to 4.65$\times$ higher decode throughput and 8.26$\times$ higher energy efficiency than state-of-the-art accelerators, with an estimated 38.4% lower per-package manufacturing cost than a prior chiplet-array architecture.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 13 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Daegun Yoon, Yunki Han, Jinlin Wu, Soohong Ahn, Jiwan Kim, Nameun Kang, Myunghyun Rhee, Donghyeon Yi, Mingoo Kang, Joohyung Kim, Ieryung Park, Minxuan Zhou, Youngpyo Joo, Hoshik Kim, Joonseop Sim
- 发布：2026-11-30；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
