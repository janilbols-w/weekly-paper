---
title: "Gannet: Accelerating Full-Batch GCN Training on Multi-SLR FPGAs"
description: "Graph Neural Networks (GNNs) have been immensely successful in social network analytics, molecular property prediction, etc."
---

**评分：42/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.12701) · [PDF](https://arxiv.org/pdf/2612.12701)

## 一句话摘要

Graph Neural Networks (GNNs) have been immensely successful in social network analytics, molecular property prediction, etc.

## 为什么值得关注

待编辑增强。

## 摘要原文

Graph Neural Networks (GNNs) have been immensely successful in social network analytics, molecular property prediction, etc. However, GNN processing inherits the sparse, irregular memory access patterns that have affected graph analytics while interleaving dense neural network operations. Full-batch training uses the entire graph in every epoch, but is confronted by a large working set, graph irregularity, and off-chip memory traffic. To avoid the associated memory bandwidth wall, previous FPGA-based GNN training efforts resorted to sampling-based methods with carefully chosen hyperparameters for algorithm-architecture co-optimizations, to obtain scalability at the cost of stochastic approximation. This work presents an energy-efficient multi-SLR FPGA-based accelerator for full-batch training for Graph Convolutional Networks (GCN), a popular GNN model. To overcome these challenges of full-batch training, we developed efficient modular dataflow and memory subsystem techniques to (1) encourage on-chip data reuse of feature vectors during memory-bound neighbourhood aggregations, (2) enable simultaneous computation of various GNN message-passing steps, and (3) keep several requests in-flight in the memory subsystem. These optimizations mitigate the memory bandwidth-related latencies by overlapping them with GNN computation, and are incorporated into our deep dataflow-based pipelined architecture, which runs on the Alveo U250 FPGA. Our GCN training accelerator achieves up to $16.74\times$ lower energy consumption per epoch relative to our 16-core/32-thread CPU baseline, and upto $2.8\times$ lower energy per epoch relative to the GPU baseline. Our GCN training accelerator outperforms our CPU baseline up to $1.6\times$ in per-epoch running time.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 13 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Kevin Jude Concessao, Unnikrishnan Cheramangalath
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
