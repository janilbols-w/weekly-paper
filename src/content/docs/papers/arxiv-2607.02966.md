---
title: "Anchor Where the Student Goes: Teacher-Regularized RL for English-Evidence Cross-Lingual RAG"
description: "Cross-lingual retrieval-augmented generation (RAG) must often answer non-English questions from English passages."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2607.02966) · [PDF](https://arxiv.org/pdf/2607.02966)

## 一句话摘要

Cross-lingual retrieval-augmented generation (RAG) must often answer non-English questions from English passages.

## 为什么值得关注

待编辑增强。

## 摘要原文

Cross-lingual retrieval-augmented generation (RAG) must often answer non-English questions from English passages. In this English-evidence regime, LLMs tend to drift into English and use the evidence unreliably. Both failures are prefix-dependent: an early slip shifts everything after it. Yet supervision on gold prefixes never sees these slips (prefix mismatch), and sequence-level rewards give sparse, high-variance updates. We propose TR-RAG, a teacher-regularized RL method. It combines a cross-lingual task reward with on-policy distillation. A frozen teacher, queried only on student-visited prefixes, provides a dense reverse-KL anchor that costs one extra forward pass in training. Across three benchmarks and two backbones, TR-RAG attains the best composite score in every setting and, in ablations, beats each ingredient alone. On BioASQ, a compact student even surpasses its 70B teacher on character 3-gram recall. Where a reward-only RL control trained on the identical reward degrades, TR-RAG keeps language consistency stable. The reward says what to improve; the anchor keeps the student stable while it improves.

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

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Haotian Zhou, Weiran Huang, Siqi Liu, Xiting Wang, Xin Zhang, Zhihao Wen
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
