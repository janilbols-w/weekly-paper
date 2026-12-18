---
title: "Light-Cone Monte Carlo: Exact Batched Incremental Inference of Message-Passing Networks inside Metropolis Chains"
description: "Metropolis sampling with a graph neural network requires many energy evaluations, each of which may change the inputs to the next."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.26150) · [PDF](https://arxiv.org/pdf/2612.26150)

## 一句话摘要

Metropolis sampling with a graph neural network requires many energy evaluations, each of which may change the inputs to the next.

## 为什么值得关注

待编辑增强。

## 摘要原文

Metropolis sampling with a graph neural network requires many energy evaluations, each of which may change the inputs to the next. We introduce Light-Cone Monte Carlo, a method that evaluates local edits in parallel and retains intermediate features across acceptances and rejections. For an L-layer network with one-hop updates on a fixed graph, we prove that edits more than 2L hops apart can share a cache snapshot. Committing any accepted subset restores the exact cached features of a fresh forward pass, and a nonlinear readout of a pooled summary requires only the acceptance tests to run in order. Across seven interatomic potentials, double-precision energy differences agree with full evaluation to within 3x10^-9 eV. On a 128,000-atom alloy, caching intermediate features reduces steady-state time per trial by 3.2-8.8x over optimised local recomputation across four potentials in both double and mixed precision.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: mixed precision
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Haipeng Yuan, Ruge Zhang, Haozhi Han, Ting Cao, Yunxin Liu, Yifeng Chen, Yunquan Zhang, Kun Li
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
