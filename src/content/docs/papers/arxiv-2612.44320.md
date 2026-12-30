---
title: "DyG-LA: Dynamic Graph Learning via Linear Attention and Recurrent Matrix States"
description: "Continuous-time dynamic graphs (CTDGs) represent interactions as timestamped events, as in social, e-learning, and decentralized finance (DeFi) networks."
---

**评分：48/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.44320) · [PDF](https://arxiv.org/pdf/2612.44320)

## 一句话摘要

Continuous-time dynamic graphs (CTDGs) represent interactions as timestamped events, as in social, e-learning, and decentralized finance (DeFi) networks.

## 为什么值得关注

待编辑增强。

## 摘要原文

Continuous-time dynamic graphs (CTDGs) represent interactions as timestamped events, as in social, e-learning, and decentralized finance (DeFi) networks. Existing models trade sequence cost against memory capacity: Transformer encoders become expensive on long histories unless events are merged into coarse patches, while memory-based models compress each node's history into a single vector where different behaviors can overwrite each other. We propose DyG-LA, which pairs a chunked linear-attention sequence encoder (RWKV-6), whose cost scales linearly on long histories, with multi-head Matrix-Valued Hidden States (MVHS) that store each node's memory in separate matrix subspaces rather than a single vector. DyG-LA also uses recency-weighted shared-neighbor counts, learns adaptive weights over its components for each prediction, and is trained with a causal mix of random and past-edge negative examples (without future leakage). Across twelve DyGLib benchmarks (3 seeds), DyG-LA outperforms eight published baselines trained with random negatives on 9 of 12 datasets under both Historical (87.17% macro AP) and Inductive (83.90%) evaluation, and stays ahead of DyGFormer and GraphMixer retrained with the same objective on UCI and on Wikipedia Historical evaluation. This training also improves frozen-backbone node classification by 1.73 to 2.70 ROC-AUC points over random-only training. On UCI and Wikipedia, DyG-LA trains 2.66-2.80x faster per epoch than DyGFormer, and at history length 2048 its encoder uses 2.86x less GPU memory than unpatched DyGFormer. On the 12.58M-event DeXposure DeFi network, singular value decomposition (SVD) of the learned MVHS matrices enables direct inspection of single-role and multi-role entities without a separate explanation model.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 13 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Hayatullah Hassanpour, Josue Obregon
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
