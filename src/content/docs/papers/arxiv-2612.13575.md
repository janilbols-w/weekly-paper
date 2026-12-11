---
title: "Many Sites, Rich Gates: Scaling LLMs with Per-Layer N-gram Embeddings"
description: "The number of parameters an LLM can hold is limited by the memory capacity of the accelerators it runs on."
---

**评分：38/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.13575) · [PDF](https://arxiv.org/pdf/2612.13575)

## 一句话摘要

The number of parameters an LLM can hold is limited by the memory capacity of the accelerators it runs on.

## 为什么值得关注

待编辑增强。

## 摘要原文

The number of parameters an LLM can hold is limited by the memory capacity of the accelerators it runs on. Structures that allow parameters to be off-loaded from accelerator memory are thus valuable and have been extensively studied. Among these, the work on adding embeddings to modern LLM architectures has reached production models. Here we introduce N-gram PLE, a per-layer embedding that indexes its tables by local n-grams and reads them through per-layer, context-dependent gates. We show that it is more scalable than prior solutions, raising the 11-task downstream average by 5.4 points over a dense 1B-parameter base model vs. only 0.7 points for an equally sized Engram module. On a 1B MoE model with 4B of tables, N-gram PLE raises the average by 3.5 points vs. 1.3 for Engram with the same table size. Controlled ablations show that three choices matter: reading the tables at many layers, gating them channel by channel with the hidden state, and keying them by n-grams. A prototype serving implementation suggests the tables can live on SSD: the table lookups overlap with the first layers of the forward pass and use only a small fraction of SSD bandwidth.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：David Tarjan
- 发布：2026-12-08；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
