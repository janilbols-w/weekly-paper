---
title: "Projected Compression: Trainable Projection for Efficient Transformer Compression"
description: "While recent large language models achieve impressive performance, their computational cost remains prohibitive."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2506.22255) · [PDF](https://arxiv.org/pdf/2506.22255)

## 一句话摘要

While recent large language models achieve impressive performance, their computational cost remains prohibitive.

## 为什么值得关注

待编辑增强。

## 摘要原文

While recent large language models achieve impressive performance, their computational cost remains prohibitive. Moreover, model sizes are expected to continue growing, as suggested by scaling laws, further motivating interest in effective compression techniques. In this work, we introduce Projected Compression (PC), a model compression technique that reduces model weights by utilizing projection modules. PC parameterizes each compressed weight as a trainable projection of the frozen base weight matrix plus a trainable direct term. This parameterization preserves access to the full pretrained weights during recovery while ultimately producing an ordinary smaller dense model. We show that PC retains the same reachable compressed weight space as direct recovery but induces a different, pretrained-weight-dependent optimization geometry. Experiments across model sizes and compression ratios show that PC improves over baselines primarily at high compression rates (70-90%), while analysis of the learned projections reveals increasing contributions from channels excluded by the initial pruning decision, and a control that zeroes the discarded pretrained weights removes nearly all of PC's advantage at 90% compression.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Maciej Stefaniak, Micha{\l} Krutul, Jan Ma{\l}a\'snicki, Miko{\l}aj Dziok, Maciej Pi\'oro, Jakub Zarzycki, Jakub Krajewski, Jan Ludziejewski, Sebastian Jaszczur, Piotr Sankowski, Marek Cygan, Kamil Adamczewski
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
