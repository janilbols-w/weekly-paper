---
title: "Sparse Mixture of Experts for Accelerating Machine-Learned Interatomic Potentials"
description: "Machine-learned interatomic potentials (MLIPs) enable atomistic simulations at a fraction of the cost of electronic structure calculations, but the growing computational demands of increasingly capable models limit the scale and duration of simulations."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > MoE 路由与专家优化

[论文原文](https://arxiv.org/abs/2612.18623) · [PDF](https://arxiv.org/pdf/2612.18623)

## 一句话摘要

Machine-learned interatomic potentials (MLIPs) enable atomistic simulations at a fraction of the cost of electronic structure calculations, but the growing computational demands of increasingly capable models limit the scale and duration of simulations.

## 为什么值得关注

待编辑增强。

## 摘要原文

Machine-learned interatomic potentials (MLIPs) enable atomistic simulations at a fraction of the cost of electronic structure calculations, but the growing computational demands of increasingly capable models limit the scale and duration of simulations. Sparse mixture-of-experts (MoE) architectures offer a way to increase model capacity without proportionally increasing inference cost. Here, we develop a sparse MoE graph-free transformer MLIP by converting the feed-forward layers of a trained dense model into smaller experts, routing each atom to a single expert per layer. We investigate fixed routing based on chemical element and learned routing with auxiliary-loss-free load balancing. Trained on the OMol25 dataset, the element-routed model recovers 81% of the force accuracy improvement achieved by increasing dense model size from 218M to 1.28B parameters, while running 4.3 times faster than the larger model and only 3% slower than the smaller one. Element routing outperforms learned routing, particularly for abundant chemical elements. In molecular dynamics, the sparse model maintains stability comparable to the larger dense model and reproduces the thermal unfolding behavior of a gas-phase polyalanine helix. These results demonstrate that sparse expert routing can substantially improve the accuracy-efficiency tradeoff of MLIPs, enabling greater model capacity without a proportional increase in inference cost.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: expert routing, mixture of experts
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Nicholas Casetti, Connor Coley
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
