---
title: "QUILL: Query-Induced Readout Leverage for Long-Context Cache Eviction"
description: "Key--Value (KV) cache eviction is a powerful technique for long-context inference in large language models, bounding the memory and latency of decoding by keeping only a fixed budget of cached pairs."
---

**评分：51/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.08713) · [PDF](https://arxiv.org/pdf/2612.08713)

## 一句话摘要

Key--Value (KV) cache eviction is a powerful technique for long-context inference in large language models, bounding the memory and latency of decoding by keeping only a fixed budget of cached pairs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Key--Value (KV) cache eviction is a powerful technique for long-context inference in large language models, bounding the memory and latency of decoding by keeping only a fixed budget of cached pairs. Existing training-free methods keep the pairs that are atypical in a single channel, either the key or the value. We find, however, that the channel in which atypicality signals importance is not fixed: it varies across models, some key-dominant and others value-dominant. What a pair contributes is neither channel in isolation but the readout it offers to the queries that attend to it, which couples the two. We therefore introduce QUILL (QUery-Induced readout Leverage for Long-context eviction), a training-free score that measures the atypicality of each pair on this readout. Under a mild assumption, the atypicality admits a closed form as a ridge leverage score that couples the values with the keys through the query covariance. A random-feature approximation further reduces the cost of the score from cubic to linear in the cache size for a fixed feature dimension, with a worst-case guarantee on the selected pairs. Extensive experiments demonstrate that QUILL surpasses state-of-the-art eviction baselines on both prefill-heavy and decoding-heavy tasks under tight cache budgets, and is the only method robust across models.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 11 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: context cache
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Bao Nguyen, Hieu Trung Nguyen, Dimitris Tsaras, Ruifeng She, Wenao Ma, Xiaojin Fu
- 发布：2026-12-05；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/nguyenngocbaocmt02/QUILL](https://github.com/nguyenngocbaocmt02/QUILL)
- 阅读深度：metadata
