---
title: "Be My Tutor: On-Policy Co-Distillation for Mutual LLM Improvement via Peer Feedback"
description: "We study multi-domain LLM training in which two models, each stronger in a different domain, co-evolve by tutoring each other through bidirectional peer feedback."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2606.14368) · [PDF](https://arxiv.org/pdf/2606.14368)

## 一句话摘要

We study multi-domain LLM training in which two models, each stronger in a different domain, co-evolve by tutoring each other through bidirectional peer feedback.

## 为什么值得关注

待编辑增强。

## 摘要原文

We study multi-domain LLM training in which two models, each stronger in a different domain, co-evolve by tutoring each other through bidirectional peer feedback. Unlike one-way distillation or single-model fine-tuning, our goal is mutual Pareto improvement: each model improves across domains without losing its original strength. To this end, we propose On-Policy Co-Distillation (OPCoD), where each student's self-teacher is conditioned on its own verified correct rollout and feedback from its peer. To make feedback exchange effective, OPCoD uses cognizance-based gating to decide when to give feedback and feedback anchoring to ground feedback in the problem. Across Science Q&A and Helpful-Harmless alignment, OPCoD achieves mutual Pareto improvement in all evaluated settings, whereas no competing baseline does.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Woohyeon Byeon, Jiwon Jeon, Jeonghye Kim, Youngchul Sung
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
