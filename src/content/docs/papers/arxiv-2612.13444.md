---
title: "DoZero: Tiny Portuguese Embedding Models Trained from Scratch"
description: "We present DoZero, a family of Brazilian-Portuguese text-embedding models with 1.5M, 7.5M and 37.5M parameters, trained from random initialization."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.13444) · [PDF](https://arxiv.org/pdf/2612.13444)

## 一句话摘要

We present DoZero, a family of Brazilian-Portuguese text-embedding models with 1.5M, 7.5M and 37.5M parameters, trained from random initialization.

## 为什么值得关注

待编辑增强。

## 摘要原文

We present DoZero, a family of Brazilian-Portuguese text-embedding models with 1.5M, 7.5M and 37.5M parameters, trained from random initialization. Each model is a single mixture-of-experts encoder with two output views: a mean-pooled single vector for classification, clustering and similarity, and 128-dimensional per-token vectors scored with MaxSim (late interaction) for search. Training has two stages. The first distills Qwen3-Embedding-8B into the single vector on 800k decontaminated Portuguese texts. The second trains both views jointly on up to 690k synthetic query-passage pairs written by an LLM and filtered by a teacher round trip, with mined hard negatives and knowledge distillation from a ColBERT teacher. On MTEB-BR, a benchmark of native Brazilian-Portuguese tasks, the 1.5M and 7.5M models reach 48.6 and 50.0 macro when the eight search tasks are routed to the MaxSim view (46.0 and 48.7 with the single vector alone). No model below 97M parameters on the MTEB-BR leaderboard scores higher. On four CPU cores the two models encode 390 and 80 passages per second, 18 and 3.7 times as many as multilingual-e5-small. In our ablations, a pretrained initialization brought no gain for the single vector, more synthetic data mattered more than the choice among ColBERT teachers, and a much larger teacher hurt a very small student. Scaling the student to 37.5M parameters adds only +1.1 macro. A comparison with the teachers suggests why: in search the students reach 91-97% of their ColBERT teachers, but they recover only 67-78% of the large teacher's pair-classification and STS quality, which points to the supervision signal rather than model capacity as the limiting factor. Models, code, training data and teacher vectors are released under permissive licenses.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 8 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Tardelli Ronan Coelho Stekel
- 发布：2026-12-08；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/tardellirs/dozero-embed](https://github.com/tardellirs/dozero-embed)
- 阅读深度：metadata
