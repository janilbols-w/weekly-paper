---
title: "SCOPE: Scalable Training-Free Semantic Coreset Selection for Long-Tailed Federated Learning"
description: "Scientific collaborations use federated learning to train models across sites without centralizing instrument data."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2603.12976) · [PDF](https://arxiv.org/pdf/2603.12976)

## 一句话摘要

Scientific collaborations use federated learning to train models across sites without centralizing instrument data.

## 为什么值得关注

待编辑增强。

## 摘要原文

Scientific collaborations use federated learning to train models across sites without centralizing instrument data. Pruning redundant samples can shorten training rounds, but local pruning may discard examples of a class that is common at one site and rare across the federation. Model-based selectors can also require warm-up training at every client and repeat the scoring pass for each new architecture. We introduce SCOPE (Semantic Coreset using Orthogonal Projection Embeddings), a training-free method for selecting coresets from long-tailed federated data. Each client scores its samples once with a frozen vision-language model and uploads seven scalars per locally represented class. The server merges these statistics into a global class profile. Clients use the profile to identify anomalies and concentrate redundancy pruning on locally abundant, globally common classes. One coreset can then serve multiple training architectures. We evaluate SCOPE on four image datasets, including scientific micrographs, on an HPC cluster. On CIFAR-100 with ViT-B-16, SCOPE selects coresets up to 20.8x faster than the model-based selectors. With 100 Tiny-ImageNet clients on 10 nodes, it reaches 98% of full-data accuracy with 31% less wall-clock time and 25% less summed client GPU time than full-data training, averaged over two seeds and with selection included. At fixed data volume, selection takes 24s for 1,000 clients on the same 10 nodes.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Md Anwar Hossen, Nathan R. Tallent, Luanzheng Guo, Ali Jannesary
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
