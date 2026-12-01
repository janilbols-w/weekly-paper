---
title: "RoDeL: Role-Decoupled Learning for Context Distillation"
description: "Context distillation converts the token memory of large language models (LLMs), such as a document in the context, into parametric memory stored in model parameters."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.37263) · [PDF](https://arxiv.org/pdf/2611.37263)

## 一句话摘要

Context distillation converts the token memory of large language models (LLMs), such as a document in the context, into parametric memory stored in model parameters.

## 为什么值得关注

待编辑增强。

## 摘要原文

Context distillation converts the token memory of large language models (LLMs), such as a document in the context, into parametric memory stored in model parameters. It involves two roles: a teacher, which has the document in its context and answers synthetic questions about it, and a student, which answers new questions by reading the memory distilled from these answers. The two roles depend on each other, but existing methods train at most one of them, or both through shared parameters. We propose RoDeL (Role-Decoupled Learning), which trains the teacher and the student as two separate adapters on a frozen base model so that the two roles co-evolve. RoDeL has two variants: RoDeL-Seq updates the two adapters sequentially, alternating between the roles, and RoDeL-Sim updates them simultaneously, in the same training step. To train the teacher, we introduce student-relayed Group Relative Policy Optimization (SR-GRPO): each of several answer sets synthesized for a document is written into its own memory adapter and rewarded by how well the student answers after reading it. With Qwen3.5-4B and only 270 training documents, RoDeL-Seq or RoDeL-Sim performs best on each of two in-domain and eight out-of-domain datasets. On average, RoDeL-Seq leads the best baseline by 3.4 points in domain and 3.3 out of domain (relative improvements of 9.8% and 7.4%), and RoDeL-Sim leads it by 9.6 and 3.5 points (27.7% and 7.9%).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ruiyi Yan, Zhuoyuan Mao, Yugo Murawaki, Yiwen Guo
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
