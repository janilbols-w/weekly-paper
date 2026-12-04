---
title: "GraphDDR: Divide-Distill-Route Framework for Large-Scale Graphs"
description: "Training graph neural networks (GNNs) on web-scale graphs remains challenging due to both the computational demands of message passing and the structural heterogeneity of large graphs."
---

**评分：41/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](http://arxiv.org/abs/2612.05204v1) · [PDF](https://arxiv.org/pdf/2612.05204v1)

## 一句话摘要

Training graph neural networks (GNNs) on web-scale graphs remains challenging due to both the computational demands of message passing and the structural heterogeneity of large graphs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Training graph neural networks (GNNs) on web-scale graphs remains challenging due to both the computational demands of message passing and the structural heterogeneity of large graphs. Existing scalable approaches primarily address computational constraints through neighborhood sampling, propagation precomputation, graph partitioning, or distributed training, while typically optimizing a single model uniformly across structurally diverse regions. To address this limitation, we propose GraphDDR, a modular Divide-Distill-Route framework that integrates structure-aware partitioning, knowledge distillation, and sparse routing for scalable graph learning. In the Divide stage, GraphDDR introduces Structure-Regime Partitioning (SRP), which groups regions with similar connectivity patterns into balanced, locality-preserving partitions for parallel GNN teacher training. In the Distill stage, teachers within each structural regime are consolidated into a student expert through Upper Confidence Bound (UCB)-guided multi-teacher distillation, which adaptively selects informative supervision at low computational cost. Finally, the Route stage uses a lightweight sparse router to select relevant experts based on node features and connectivity information from a compact inter-partition graph, capturing cross-partition context without full-graph message passing. This decoupled design supports evolving real-world graphs by incorporating new experts while updating only the router and task head. Experiments on large-scale node classification and link prediction benchmarks demonstrate that GraphDDR achieves competitive or superior performance while reducing computational cost and memory consumption.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distributed training
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Mohit Meena, Yash Punjabi, Mahesh Chandran
- 发布：2026-12-03；更新：2026-12-03
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
