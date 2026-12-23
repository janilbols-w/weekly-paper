---
title: "Discretize First, Propagate Later: Revisiting Text-Free Multi-Domain Graph Foundation Models"
description: "Multi-domain graph pre-training is essential for developing graph foundation models (GFMs) capable of cross-domain generalization."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.34730) · [PDF](https://arxiv.org/pdf/2612.34730)

## 一句话摘要

Multi-domain graph pre-training is essential for developing graph foundation models (GFMs) capable of cross-domain generalization.

## 为什么值得关注

待编辑增强。

## 摘要原文

Multi-domain graph pre-training is essential for developing graph foundation models (GFMs) capable of cross-domain generalization. Previous works primarily focus on designing adaptation strategies to mitigate distribution shifts across graph domains, but overlook the sensitivity of feature transformation layers in the shared graph neural network (GNN) encoder to inconsistent coordinate semantics, as well as the generalization potential of graph propagation. To investigate these issues, we revisit the standard text-free GFM pipeline of feature alignment, graph encoding, and pre-training objectives. We find that (i) feature dimensional alignment alone cannot guarantee consistent coordinate semantics across domains; (ii) a neighboring subgraph discrimination objective can induce two-hop structural affinity without encoder-side propagation; and (iii) removing propagation layers during source pre-training improves transfer performance. Motivated by these insights, we propose DISPEL, a GFM based on the Discretize First, Propagate Later strategy. Specifically, DISPEL maps continuous multi-domain graph features into discrete tokens via vector quantization to establish a unified binary interface across diverse domains, and defers GNN propagation to downstream target-graph adaptation without explicit message passing during pre-training. Theoretical analysis shows that this asymmetric encoder design effectively controls the propagation of source graph structural perturbations, thereby tightening the target-domain risk bound. Extensive experiments demonstrate that DISPEL consistently outperforms state-of-the-art GFM baselines across diverse few-shot tasks with favorable scalability. The code is available at https://github.com/chenx-hi/DISPEL/.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Xiang Chen, Zhiwen Tang, Jiahui Wang, Hao Peng, Kun Yue
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/chenx-hi/DISPEL/](https://github.com/chenx-hi/DISPEL/)
- 阅读深度：metadata
