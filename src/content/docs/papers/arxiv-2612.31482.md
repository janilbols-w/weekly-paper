---
title: "Video KV Cache Compression via Coverage-Aware Selection"
description: "Video transformers store the key-value (KV) vectors of past tokens in a cache to accelerate inference, but for growing inputs such as streaming video, this cache requires substantial memory and computation."
---

**评分：50/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.31482) · [PDF](https://arxiv.org/pdf/2612.31482)

## 一句话摘要

Video transformers store the key-value (KV) vectors of past tokens in a cache to accelerate inference, but for growing inputs such as streaming video, this cache requires substantial memory and computation.

## 为什么值得关注

待编辑增强。

## 摘要原文

Video transformers store the key-value (KV) vectors of past tokens in a cache to accelerate inference, but for growing inputs such as streaming video, this cache requires substantial memory and computation. Nearby video frames often show repeated content, producing similar KVs whose redundancy should be judged by their effect on the attention output. Existing methods typically rely on individual KV scores or feature similarity, which do not quantify this visual redundancy in terms of the attention output. We therefore evaluate this redundancy through substitution, deriving a pairwise substitution cost from an upper bound on the first-order attention output change when one KV replaces another. Treating this cost as a dissimilarity between KVs, we propose CASK (Coverage-Aware Selection of KVs), a new video KV cache compression method that maximizes coverage, i.e., how well the selected KVs can substitute for the evicted ones. As exactly maximizing coverage is NP-hard, CASK combines a factorized cost with an efficient greedy algorithm based on the monotone and submodular structure of the coverage. Experiments show that, compared to baselines under the same KV cache budget, CASK improves the accuracy of the strongest baseline by up to 10.8% on video understanding benchmarks, and it also improves video generation quality.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 13 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Kunwoong Kim, JB Kim, Suhyeok Jang, Woomin Song, Sihyun Yu, Daewon Choi, Jinwoo Shin
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
