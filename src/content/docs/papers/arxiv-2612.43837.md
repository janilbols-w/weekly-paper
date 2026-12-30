---
title: "Weight-Generative Distillation for Efficient Semantic Filtering"
description: "Next-generation DBMSes must have the ability to process natural language semantic predicates."
---

**评分：46/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.43837) · [PDF](https://arxiv.org/pdf/2612.43837)

## 一句话摘要

Next-generation DBMSes must have the ability to process natural language semantic predicates.

## 为什么值得关注

待编辑增强。

## 摘要原文

Next-generation DBMSes must have the ability to process natural language semantic predicates. However, existing techniques that either evaluate an LLM on each tuple or distill a proxy model from a subset of labeled data must still pay for expensive LLM inference. We propose Weight-Generative Distillation (WGD): We train a single hypernetwork that maps natural language predicates directly to lightweight classifiers. At query time, a single forward pass of the hypernetwork generates a low-cost classifier that scans the entire collection and outputs the predictions, without requiring labeled examples or parameter updates. We evaluate WGD on 80 predicates across four corpora with an average of 11,772 documents each. WGD achieves classification accuracy comparable to that of the Transformer-based cross-encoder (87.13% vs. 87.93%) while delivering orders of magnitude higher throughput. Specifically, WGD scans 117.84M document tokens/s on an NVIDIA RTX A6000 and 28.90M on an AMD Ryzen 7 9700X, corresponding to 5,716x and 51,384x the throughput of the cross-encoder, respectively.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Zijie Zhao, Ryan Marcus
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
