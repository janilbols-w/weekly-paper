---
title: "Recurrent In-Context Learning for Tabular Foundation Models"
description: "Tabular foundation models (TFMs) predict unlabeled rows via in-context learning, traditionally scaling by stacking distinct transformer layers, a design that tightly couples compute to model size."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2610.14998) · [PDF](https://arxiv.org/pdf/2610.14998)

## 一句话摘要

Tabular foundation models (TFMs) predict unlabeled rows via in-context learning, traditionally scaling by stacking distinct transformer layers, a design that tightly couples compute to model size.

## 为什么值得关注

待编辑增强。

## 摘要原文

Tabular foundation models (TFMs) predict unlabeled rows via in-context learning, traditionally scaling by stacking distinct transformer layers, a design that tightly couples compute to model size. In this work, it we ask whether strong tabular performance requires unique parameters at every layer, or simply sufficient computational depth. We introduce Tab-Loop, an architecture that iteratively applies a small set of shared layers in a loop, re-injecting the encoded table at each step and using a single decoder to read out predictions at any depth. Across controlled scaling studies and real-world benchmarks, we find that performance is driven by computational depth rather than distinct parameter count: reducing distinct blocks from 12 to 1 at a fixed depth leaves held-out loss unchanged, while at frontier scale, Tab-Loop matches standard baselines on TabArena and TALENT with 62\% fewer parameters. This recurrent design also unlocks practical inference gains, allowing models to run additional loops to improve accuracy without retraining, or use adaptive halting to cut average depth from 8 loops down to 3.3 with near-identical accuracy, all while reducing peak GPU memory and storage overhead. These results show that a tabular foundation model's size need not grow with the computation it performs, which makes inference-time depth a practical way to scale smaller models. We will release our models to support future research.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Tejas Vaidhya, Gaurav Sahu, Ishita Sanjay Hiremath, Irina Rish
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
