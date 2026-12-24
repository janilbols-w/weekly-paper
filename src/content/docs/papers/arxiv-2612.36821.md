---
title: "PACTO: Scalable Learning-Based Coded Task Offloading in D2D-Assisted Edge Computing"
description: "Combining coded computation with efficient resource selection can reduce processing delays for distributed applications at the network edge, but computation placement for concurrent tasks becomes more complex as the workload and the number of devices grow."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.36821) · [PDF](https://arxiv.org/pdf/2612.36821)

## 一句话摘要

Combining coded computation with efficient resource selection can reduce processing delays for distributed applications at the network edge, but computation placement for concurrent tasks becomes more complex as the workload and the number of devices grow.

## 为什么值得关注

待编辑增强。

## 摘要原文

Combining coded computation with efficient resource selection can reduce processing delays for distributed applications at the network edge, but computation placement for concurrent tasks becomes more complex as the workload and the number of devices grow. In this paper, we propose PACTO, a scalable and model-free deep reinforcement learning method for coded task offloading to efficiently distribute workloads in device-to-device (D2D)-assisted edge environments. The PACTO architecture is based on Transformer-based encoding and parallel scheduling mechanisms that shorten scheduling time while supporting large workloads and networks. We evaluate the proposal through discrete-event simulations that show how scheduling time is roughly halved for large task batches. Moreover, the PACTO policy extends to systems with up to 100 devices without size-specific retraining, while workload-distribution efficiency improves over equivalent sequential approaches and near-optimal benchmarks.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: offloading
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Diego Cajaraville-Aboy, Ana Fern\'andez-Vilas, Rebeca P. D\'iaz-Redondo, Manuel Fern\'andez-Veiga
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
