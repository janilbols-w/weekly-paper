---
title: "Put the Gold Labels on the Shortcut-Breaking Data: Label Allocation for Robust Distillation from LLM Teachers"
description: "Small classifiers are distilled from a large language model teacher's labels and made robust by adding training pairs that break a shortcut, a surface cue that often points to the right label but can mislead models that ignore meaning."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.42458) · [PDF](https://arxiv.org/pdf/2612.42458)

## 一句话摘要

Small classifiers are distilled from a large language model teacher's labels and made robust by adding training pairs that break a shortcut, a surface cue that often points to the right label but can mislead models that ignore meaning.

## 为什么值得关注

待编辑增强。

## 摘要原文

Small classifiers are distilled from a large language model teacher's labels and made robust by adding training pairs that break a shortcut, a surface cue that often points to the right label but can mislead models that ignore meaning. The out-of-distribution gain of these added pairs is partly lost through the teacher's labels on them: over three sentence-pair tasks and five teachers, it is smaller than under human (gold) labels in 13 of 15 cases. The loss is tied to which pairs the teacher labels, not only how often it errs: gold labels on the added pairs restore the gain, gold labels on the original pairs (the base) do not, and equally many teacher errors cost more on the added pairs. For out-of-distribution accuracy, human labels should go to the added pairs, not where the teacher is least confident. This rule, Gold-on-Added (GoA), significantly beats plain distillation and the reverse allocation in all seven teacher-task combinations and is ahead of or equivalent to uncertainty allocation, which is more accurate in-distribution. If an auxiliary classifier labels the remaining pairs, an eighth of the gold labels, split over both sets, averages within .01 of all-gold in-distribution accuracy and exceeds its out-of-distribution accuracy.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Seunghui Jwa, Minsu Oh, Chanjun Park, Yeo-Chan Yoon
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
