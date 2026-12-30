---
title: "Small Vectors, Lost Meaning: Why Embedding Compression Reverses Fine-Grained Decisions that Benchmarks Miss"
description: "Embedding indexes are shrunk by truncation and quantization, justified by small benchmark losses."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.43014) · [PDF](https://arxiv.org/pdf/2612.43014)

## 一句话摘要

Embedding indexes are shrunk by truncation and quantization, justified by small benchmark losses.

## 为什么值得关注

待编辑增强。

## 摘要原文

Embedding indexes are shrunk by truncation and quantization, justified by small benchmark losses. We ask whether benchmarks hide damage to fine-grained meaning. We score minimal pairs for negation, exclusion, negation scope, numbers and antonyms next to identically scored coarse controls, under 57 compression settings for ten open and commercial encoders. Binary codes keep 97% of benchmark performance yet reverse (flip) 30% of query--document negation decisions, against at most 7% on controls, while accuracy barely moves. One in eight answers of a retrieval-augmented LLM changes too. Fine-grained decisions are based on margins 10--100 times smaller than coarse ones. The geometry of the codes explains which decisions flip: sign codes measure angles, shrinking the gaps between moderately similar texts such as queries and documents, while scalar codes round away differences that near-identical texts do not share. Without fitting any parameters to observed flip rates, these models predict flips from full-precision vectors alone (r=0.995 over 648 conditions) and account for nearly all of the query--document excess; negation itself adds little. Negation fine-tuning protects decisions at a cost in general retrieval quality; shallow int8 rescoring removes most of the loss. We release the test sets and a tool that predicts flips before compression, and recommend reporting flip rates whenever embeddings are compressed.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int8, quantization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Muhammad Imran, Tayyab Rasheed, Carlos G\'omez-Rodr\'iguez
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
