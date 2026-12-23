---
title: "Detecting Hallucinations on the Fly with Ensembles of Linear Probes"
description: "Automatically detecting hallucinations in large language models (LLMs) is essential for the reliability and safety of AI."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.34542) · [PDF](https://arxiv.org/pdf/2612.34542)

## 一句话摘要

Automatically detecting hallucinations in large language models (LLMs) is essential for the reliability and safety of AI.

## 为什么值得关注

待编辑增强。

## 摘要原文

Automatically detecting hallucinations in large language models (LLMs) is essential for the reliability and safety of AI. Existing internal-representation-based detectors achieve strong accuracy but often require costly post-generation processing. We propose FLEET, a hallucination detection method that selectively ensembles linear probes trained on diverse internal representations and applies them on the fly during generation. By combining informative probes, FLEET achieves high detection accuracy without relying on large nonlinear classifiers. Crucially, FLEET exploits probe linearity to accumulate scalar scores during generation without storing high-dimensional activations, preserving the predictions of its offline counterpart. Experiments across three benchmarks and three LLMs show that FLEET achieves detection accuracy comparable to that of substantially larger nonlinear detectors. FLEET also enables early prediction of answer-level hallucinations using only a small fraction of each generated answer. Across batch sizes ranging from 1 to 64, FLEET adds less than 1\% generation-time overhead on average, with negligible additional GPU memory usage. These findings demonstrate that accurate hallucination detection can be achieved during LLM generation with negligible computational overhead.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ryuhei Miyazato, Shunsuke Kitada, Satoshi Hara
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
