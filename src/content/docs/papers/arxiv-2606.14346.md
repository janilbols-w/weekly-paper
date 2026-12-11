---
title: "Squeeze-Release: Iterative Pruning with Exact Structural Minimization"
description: "Unstructured pruning produces sparse weight tensors, but the standard implementation keeps tensor shapes unchanged so the deployed model is no smaller than before pruning."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2606.14346) · [PDF](https://arxiv.org/pdf/2606.14346)

## 一句话摘要

Unstructured pruning produces sparse weight tensors, but the standard implementation keeps tensor shapes unchanged so the deployed model is no smaller than before pruning.

## 为什么值得关注

待编辑增强。

## 摘要原文

Unstructured pruning produces sparse weight tensors, but the standard implementation keeps tensor shapes unchanged so the deployed model is no smaller than before pruning. We build on an exact structural rewrite, which we call minimization, that converts a masked network into a smaller dense network with the same forward function up to floating-point rounding. The Squeeze-Release cycle iterates pruning and minimization with an intermediate release step that removes pruning constraints from the remaining weights, allowing previously disabled parameters to participate in subsequent training without increasing the network size. Successive cycles use that capacity to find structural redundancy a single pass cannot reach. We additionally introduce CompensatedLayerNorm, a function-preserving replacement for LayerNorm that extends minimization to pre-bottleneck channel reduction in ConvNeXt. Squeeze-Release reduces the deployable parameter count by a factor of 39.6 for a fully-connected network and 14.8 for a modern convolutional neural network (ConvNeXt-Tiny), at comparable accuracy to the iterative pruning baseline. We also demonstrate post-hoc minimization on a pruned vision transformer.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Roman Denkin, Ida Akerholm, Prashant Singh, Ida-Maria Sintorn
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
