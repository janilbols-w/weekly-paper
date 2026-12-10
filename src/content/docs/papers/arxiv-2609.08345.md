---
title: "CoVeR: Coverage-Based Token Pruning for Multi-View 3D Reasoning in VLMs"
description: "Multi-view images enable 2D Vision-Language Models (VLMs) to reason about 3D scenes, but they also produce many redundant visual tokens, increasing inference cost."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2609.08345) · [PDF](https://arxiv.org/pdf/2609.08345)

## 一句话摘要

Multi-view images enable 2D Vision-Language Models (VLMs) to reason about 3D scenes, but they also produce many redundant visual tokens, increasing inference cost.

## 为什么值得关注

待编辑增强。

## 摘要原文

Multi-view images enable 2D Vision-Language Models (VLMs) to reason about 3D scenes, but they also produce many redundant visual tokens, increasing inference cost. Moreover, retaining all tokens is not always necessary: a smaller, carefully selected set can reduce redundancy while preserving reasoning performance. To this end, we introduce CoVeR, a deterministic, training-free token selection method based on 3D spatial coverage. Given posed RGB-D views, CoVeR first selects representative tokens from occupied voxels and then expands the selection using farthest-point sampling until a specified token budget is reached. This two-stage approach preserves coverage of the observed scene while providing an exact per-scene token count. Extensive experiments show CoVeR outperforms prior SOTAs on all three 3D reasoning benchmarks and generalizes as a plug-and-play module tested across four VLMs. Notably, with only $\approx$8% of visual tokens, it preserves 93.5% of full-token performance, surpassing SOTA by 3.9 percentage points on average across benchmarks. Project Page: https://humansensinglab.github.io/CoVeR

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Nhat-Tan Bui, Varshini Elangovan, Arun Reddy Anugu, Sreyas Mohan, Wei Ye, Dilin Wang, JQ Huang, Rakesh Ranjan, Aviral Chharia, Fernando De la Torre
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
