---
title: "Sub-Millisecond Causal Transformer Reranking for Mobile Pinyin Input"
description: "Causal character language models resolve homophone ambiguity in Pinyin and 9-key T9 input much better than $n$-gram backoff tables, but they are difficult to deploy inside a mobile keyboard extension: general-purpose neural runtimes allocate tens of megabytes of dirty heap, and scoring $K$ multi-character candidates over a $10^4$-character vocabulary spends "
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.23074) · [PDF](https://arxiv.org/pdf/2612.23074)

## 一句话摘要

Causal character language models resolve homophone ambiguity in Pinyin and 9-key T9 input much better than $n$-gram backoff tables, but they are difficult to deploy inside a mobile keyboard extension: general-purpose neural runtimes allocate tens of megabytes of dirty heap, and scoring $K$ multi-character candidates over a $10^4$-character vocabulary spends 

## 为什么值得关注

待编辑增强。

## 摘要原文

Causal character language models resolve homophone ambiguity in Pinyin and 9-key T9 input much better than $n$-gram backoff tables, but they are difficult to deploy inside a mobile keyboard extension: general-purpose neural runtimes allocate tens of megabytes of dirty heap, and scoring $K$ multi-character candidates over a $10^4$-character vocabulary spends roughly half its time in the output softmax and the rest repeating projections over shared prefixes. We describe a standalone C++17 and ARM NEON reranker over read-only mmap weights that scores candidate pools in 0.14 ms median per-keystroke latency (0.29 ms end-to-end) using 338 KiB of neural heap. A small $\log Z$ regression head replaces the vocabulary-wide softmax with one quantized row dot product per character, while committed left-context KV states persist across keystrokes and candidate prefixes fold into a bounded breadth-first tree evaluated in one INT8 GEMM call. On a contrastive polysemous disambiguation set, causal reranking improves Top-1 accuracy over an equal-budget dual-encoder neural hybrid by 21.37 percentage points. In a separate lattice ablation, isolating exact and fault-tolerant Viterbi buckets reduces clean-phrase false corrections by 88.9%.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int8, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Mike Sun
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
