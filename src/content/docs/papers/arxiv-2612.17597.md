---
title: "EfficientJev: Data-Free Typed Decision Acceleration with Binary Balanced Permutations for LLM Agents"
description: "Typed decisions have emerged for large language model agents to make frequent decisions efficiently in dynamically changing contexts."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.17597) · [PDF](https://arxiv.org/pdf/2612.17597)

## 一句话摘要

Typed decisions have emerged for large language model agents to make frequent decisions efficiently in dynamically changing contexts.

## 为什么值得关注

待编辑增强。

## 摘要原文

Typed decisions have emerged for large language model agents to make frequent decisions efficiently in dynamically changing contexts. This efficiency comes from fast prefill-based option scoring instead of slow generation, but the scoring is largely biased by the option order. Permutation at runtime reduces this bias error by averaging the scores over several option orders (Layouts). However, its computational cost grows in proportion to the number of Layouts, up to K! for K options, so making it efficient yet accurate remains a challenge. We introduce EfficientJev, a novel data-free framework that accelerates typed decisions without post-training or calibration. EfficientJev introduces the Binary Balanced Layout set that largely reduces the order bias with only O(log K) Layouts. We extend this approach with cross-Layout KV reuse, which approximates the given Layout set from a few exact Layouts, and propose permutation-aware sparse inference, both of which further reduce latency for any given Layout set. Across 16 models and 18 benchmarks, EfficientJev achieves higher accuracy than prior works at 1.3 to 3.8x lower latency and matches or exceeds reasoning on most models at 8.5 to 156x lower latency.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: sparse inference
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Hyesung Jeon, Horia Margarit, Khushi Gupta, Jinwon Lee, Jae-Joon Kim
- 发布：2026-12-14；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
