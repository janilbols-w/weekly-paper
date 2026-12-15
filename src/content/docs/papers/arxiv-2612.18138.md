---
title: "Budget-Constrained Pruning through a Bilevel Continuous Relaxation"
description: "Structured pruning cuts the inference cost of a neural network by removing entire structures, such as neurons, convolutional filters, channels or attention heads."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.18138) · [PDF](https://arxiv.org/pdf/2612.18138)

## 一句话摘要

Structured pruning cuts the inference cost of a neural network by removing entire structures, such as neurons, convolutional filters, channels or attention heads.

## 为什么值得关注

待编辑增强。

## 摘要原文

Structured pruning cuts the inference cost of a neural network by removing entire structures, such as neurons, convolutional filters, channels or attention heads. Choosing which structures to remove under a FLOP budget is a combinatorial problem: the number of subnetworks that fit the budget grows exponentially with network size. We study a bilevel continuous relaxation of this problem. Each structure carries a score in $[0,1]$, and the scores range over the budget polytope, the convex hull of the feasible binary masks. A single parameter couples the scores to the weights: it leaves a structure untouched when its score is one, and drives its weights to zero as the score approaches zero. Minimizing over the weights leaves a continuous objective on the polytope that lower-bounds the combinatorial problem at every value of the parameter. As the coupling grows the bound becomes tight and the minimizers concentrate on vertices, so the limit is a feasible binary mask. Inspired by this theory, we propose an algorithm, which anneals the coupling over a few iterations, at each step training the weights and moving the scores by a Frank--Wolfe step toward the feasible mask that keeps the structures with the highest importance per FLOP. The pruned network it returns meets the specified budget exactly. Across a range of architectures and datasets, and over a wide range of compression levels, our algorithm matches the strongest competing method under a matched training protocol, with its margin over existing pruners widening as compression increases.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Anant Mathur, Zdravko Botev, Sarat Babu Moka
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
