---
title: "Clustering-Friendly Image Representations via Fusion of Global Semantic and Local Relational Embeddings"
description: "Image-text models such as CLIP provide powerful pre-trained visual features that enable strong zero-shot transfer and have been widely adopted in unsupervised learning."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.41055) · [PDF](https://arxiv.org/pdf/2611.41055)

## 一句话摘要

Image-text models such as CLIP provide powerful pre-trained visual features that enable strong zero-shot transfer and have been widely adopted in unsupervised learning.

## 为什么值得关注

待编辑增强。

## 摘要原文

Image-text models such as CLIP provide powerful pre-trained visual features that enable strong zero-shot transfer and have been widely adopted in unsupervised learning. However, for image clustering on specific datasets, representations extracted from foundation models are not always well-suited to the target data distribution, thereby limiting their effectiveness. To address this issue, we propose FSRC, a deep clustering framework that introduces a new paradigm of adapting pretrained representations to unlabeled data structures before optimizing cluster assignments. Specifically, FSRC introduces a Local Relation Encoder (CNN+GAT) to capture relational cues among image patches and generate local relational embeddings, which complement the global semantic embeddings extracted from foundation visual models. These two types of embeddings are integrated through a mutual distillation mechanism that jointly optimizes the global and local clustering heads using distillation, alignment, and entropy losses, promoting consistency and enhancing representational separability. Based on the fused representations, a lightweight clustering classifier is trained with cross-entropy and entropy losses to generate and iteratively refine pseudo-labels, yielding the final clustering assignments. Extensive experiments on 18 benchmark datasets demonstrate that modeling local relational information significantly improves representation separability, as measured by triplet accuracy. FSRC achieves state-of-the-art clustering performance with strong stability across 7 different visual models. Project page: https://zizhjiu.github.io/FSRCPage/

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Feijiang Li, Zizheng Jiu, Yuhua Qian, Jieting Wang, Liang Du
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
