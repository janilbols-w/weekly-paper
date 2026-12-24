---
title: "A CUDA-centric fixed-radius nearest-neighbor implementation for point clouds"
description: "Fixed-radius nearest-neighbor (FRNN) search is a basic operation in scientific computing and in graph-based machine learning, where it builds the neighborhood graph that downstream models operate on."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.35755) · [PDF](https://arxiv.org/pdf/2612.35755)

## 一句话摘要

Fixed-radius nearest-neighbor (FRNN) search is a basic operation in scientific computing and in graph-based machine learning, where it builds the neighborhood graph that downstream models operate on.

## 为什么值得关注

待编辑增强。

## 摘要原文

Fixed-radius nearest-neighbor (FRNN) search is a basic operation in scientific computing and in graph-based machine learning, where it builds the neighborhood graph that downstream models operate on. Existing GPU implementations, such as the widely used uniform-grid FRNN library for PyTorch, are fast, but their performance degrades as the dimension grows. We present libFRNN, an exact, standalone C++/CUDA FRNN library that is substantially faster than this baseline on point clouds with ten to thirty dimensions and a large cap on the number of neighbors per point. Its kernels were optimized with an AI-driven workflow described in a companion paper. Here we describe the resulting implementation, including the application of a principal-axis basis to the uniform grid: a principal component analysis (PCA) rotation aligns the grid axes with the highest-variance directions. The rotation is used only to assign and prune grid cells, and distances are evaluated in the original coordinates, so the output remains exact. On simulated ATLAS Inner Tracker (ITk) events, libFRNN builds identical graphs with a median speedup of 2.98x (up to 3.5x) and reduces peak GPU memory by 44%. Disabling only the rotation makes it 1.43x slower on these events and 1.3-1.6x slower on synthetic inputs with 12 to 32 dimensions and at least $5\times10^5$ points. On isotropic or uniform data, where no direction dominates, the rotation does not help; at 24 dimensions both grid libraries then scan nearly all points, and libFRNN is up to 1.2x slower than the original library at $10^5$ points and 1.2-1.8x faster at larger point counts. Below about $10^4$ points a tiled brute force is faster than either grid library. libFRNN can replace the original library in the graph-construction step of tracking pipelines based on graph neural networks (GNNs).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Debashish Ratnam, Xiangyang Ju
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
