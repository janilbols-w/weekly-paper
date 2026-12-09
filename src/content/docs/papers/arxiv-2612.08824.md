---
title: "Throughput optimal batching of tokens for LLM Inference"
description: "Efficient large language model (LLM) inference is crucial to meeting the growing demand for generative AI applications."
---

**评分：43/100** · LLM 高效推理 > Serving 与分布式推理 > Prefill-Decode 解耦

[论文原文](https://arxiv.org/abs/2612.08824) · [PDF](https://arxiv.org/pdf/2612.08824)

## 一句话摘要

Efficient large language model (LLM) inference is crucial to meeting the growing demand for generative AI applications.

## 为什么值得关注

待编辑增强。

## 摘要原文

Efficient large language model (LLM) inference is crucial to meeting the growing demand for generative AI applications. LLM inference typically consists of two types of computations: prefill, which is compute-intensive, and decode, which is memory-intensive. The schedulers typically batch decodes from several prompts to improve GPU utilization. Earlier, they interleaved prefill and decode phases, which introduced decode stalls and switching-delay overheads. Recent works have proposed simultaneous prefill and decode, which eliminate decode stalls and switching overheads, thereby improving system throughput. However, determining the appropriate batch composition remains challenging since a GPU batch's execution time depends on the prefill-decode split. Existing LLM inference engines heuristically compute the prefill-decode split subject to resource constraints. In this article, we propose a measurement-driven analytical framework that predicts the optimal prefill-decode split, thereby maximizing system throughput while minimizing resource waste. We formulate a linear program whose solution guides the construction of our batch-composition-aware scheduling policy. In experiments, we observe up to a 50% gain in throughput over the baseline scheduling policy.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: prefill-decode
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Moonmoon Mohanty, Arpan Mukhopadhyay, UmaMaheswari Devi, Pratibha Moogi, Preetam Patil, Parimal Parag
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
