---
title: "Prof-K: Probabilistic One-Pass Filtering for Efficient Top-k Selection"
description: "Top-k selection is a fundamental primitive in information retrieval and modern machine learning, from sparse activations to attention pruning."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2608.12573) · [PDF](https://arxiv.org/pdf/2608.12573)

## 一句话摘要

Top-k selection is a fundamental primitive in information retrieval and modern machine learning, from sparse activations to attention pruning.

## 为什么值得关注

待编辑增强。

## 摘要原文

Top-k selection is a fundamental primitive in information retrieval and modern machine learning, from sparse activations to attention pruning. Exact methods incur high memory and compute overhead, while approximate methods rely on brittle heuristics that degrade under adversarial or heavy-tailed inputs. We introduce Prof-K, a fast, memory-efficient and distribution-agnostic algorithm for exact top-k selection based on a single filtering pass: a small random sample estimates a threshold, the N inputs are streamed once into a compact buffer, and an exact top-k routine on this buffer returns the result. A run-time check on the GPU detects the rare failures, so the result is always exact and a user-specified $\varepsilon$ bounds only how often a retry or slower fallback runs. This frequency depends only on N, k and the parameters, not on the data; we derive it exactly. Unlike radix selection, Prof-K can select scores as they are computed: the threshold and buffer are fixed before the remaining scores exist, so when only the top-k of a large score matrix is needed, as in top-k sparse autoencoders (SAEs), sparse attention and nearest-neighbor retrieval, this matrix is never materialized. This speeds up BatchTopK SAE training steps by up to 2.2x and DeepSeek-V3.2's sparse-attention indexer by up to 1.5x on its unmodified scorer and 1.75x when fused. On large single-row inputs of 2^25 elements or more, it is up to 17x faster than PyTorch topk and 3x faster than RadiK, the state-of-the-art radix selection, with megabytes of extra memory where RadiK needs gigabytes. On batches with rows of 2^16 elements or more, at least 2^25 in total, and k from 16 to 1024, it is 2.0 to 7.9x faster than PyTorch and up to 3.5x faster than RadiK. On smaller inputs, where every method takes a fraction of a millisecond, other selectors are on par or faster. Prof-K also speeds up top-k gradient sparsification.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Tadeusz Dziarmaga, Witold Sikora, {\L}ukasz Struski, Jacek Tabor, Marcin Mazur
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
