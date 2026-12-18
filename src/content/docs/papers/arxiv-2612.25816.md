---
title: "Internalizing the Unspoken: Test-Time Self-Distillation for Implicit Response Control in Speech Language Models"
description: "In a long spoken conversation, the right reply often depends on a state the user never restates."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.25816) · [PDF](https://arxiv.org/pdf/2612.25816)

## 一句话摘要

In a long spoken conversation, the right reply often depends on a state the user never restates.

## 为什么值得关注

待编辑增强。

## 摘要原文

In a long spoken conversation, the right reply often depends on a state the user never restates. Their emotion drifts, a calm voice turns pressed, or a preference set dozens of turns earlier still holds. Speech language models usually reread the whole dialogue at every turn, yet the cue fades as the history grows, most of all when it lives in the voice. We propose SOFT (Self-distillation Of Fast-weights at Test-time), which keeps this state in a small set of session weights. At each turn, the frozen model reads the full history as a teacher, and a short-window student with 0.08M to 0.13M fast weights learns to match it without labels. The student writes its replies back into the dialogue, so later teachers read a better history, and this loop lets SOFT surpass full-context decoding on the same backbone. On two backbones, SOFT improves control of emotion, prosody, and long-range preference over short- and full-context decoding under both LLM judges and human raters, and it keeps its lead when a simulated user reacts to its replies. Verbatim recall is the exception, but adding the state to full-history decoding raises exact-memory hits from 0.41 to 0.60. Our code is available at https://github.com/JensenYX/SOFT.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Yuxiang Wang, Kunyu Feng, Haoning Xu, Shengbo Cai, Yingda Shen, Liqiang Zhang, Zhizheng Wu
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/JensenYX/SOFT](https://github.com/JensenYX/SOFT)
- 阅读深度：metadata
