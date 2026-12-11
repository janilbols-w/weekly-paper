---
title: "Expressivity Gains and Frozen-KV Bottlenecks in Looped Transformers"
description: "Looped Transformers scale test-time compute by reusing a weight-shared block, yet refreshing all context keys and values every loop costs $O(Tn^2)$ attention operations and scales autoregressive KV memory by $T$."
---

**评分：38/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.12433) · [PDF](https://arxiv.org/pdf/2612.12433)

## 一句话摘要

Looped Transformers scale test-time compute by reusing a weight-shared block, yet refreshing all context keys and values every loop costs $O(Tn^2)$ attention operations and scales autoregressive KV memory by $T$.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped Transformers scale test-time compute by reusing a weight-shared block, yet refreshing all context keys and values every loop costs $O(Tn^2)$ attention operations and scales autoregressive KV memory by $T$. Caching keys and values once keeps attention linear in $n$ with a single cache, but often degrades reasoning accuracy. Comparing standard looped Transformers (LT) against frozen-KV looped Transformers (FLT), we show that their expressivity boundary depends on parallel cross-loop context updates. Through parallel updates, LT matches any unshared Transformer of the same depth without extra heads, folds arbitrarily many one-layer heads into two single-head loops, and solves parity in two loops with logarithmic positional encodings. Two-loop FLT still matches LT when a few adaptive queries over the raw context suffice, as on orderedness and length-dependent parity. Under finite-precision tiled softmax, however, freezing an uncontextualized input KV cache reduces any $T$-loop FLT to a $T$-round two-party communication protocol across any input partition. This forces at least $k$ loops on $k$-hop layered pointer chasing versus $\lceil\log_2(k+1)\rceil$ for LT, and linearly many loops on set disjointness versus two for LT. Contextualizing the cache with initial LT loops before freezing halves the remaining sequential FLT loops per initial loop while keeping later loops linear in $n$. Controlled experiments and exact analytical verification confirm our theory.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Qizhuo Xie, Fang Niu, Jiaxuan He, Hui Qiu, Qi Zheng, Xiangyu Wu, Bin Chong, Tieke He
- 发布：2026-12-08；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
