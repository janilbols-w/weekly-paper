---
title: "Folding Pretrained Tabular Foundation Models"
description: "Tabular foundation models now scale past a billion parameters, with nearly all weights concentrated in deep stacks of non-shared in-context learning (ICL) blocks."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.42556) · [PDF](https://arxiv.org/pdf/2612.42556)

## 一句话摘要

Tabular foundation models now scale past a billion parameters, with nearly all weights concentrated in deep stacks of non-shared in-context learning (ICL) blocks.

## 为什么值得关注

待编辑增强。

## 摘要原文

Tabular foundation models now scale past a billion parameters, with nearly all weights concentrated in deep stacks of non-shared in-context learning (ICL) blocks. We ask whether these pretrained models can be compressed substantially post-training while preserving zero-shot accuracy and calibration, without training a smaller architecture from scratch. Weight-tied recurrence is a natural candidate, yet naively pruning or looping a pretrained stack collapses probability calibration even though adjacent core layers show gradual representational evolution under standard similarity metrics. Auditing five pretrained backbones points to a scale-mismatch mechanism in pre-norm ICL stacks: they develop a steep unnormalized norm ramp in their final layers that scale-invariant metrics miss, so feeding a low-norm looped state directly into the readout block overwhelms its residual branch and distorts predictions. Guided by this finding, we introduce Rondo, an adapter-free post-training folding framework pairing a Prelude-Loop-Coda layout with a learned pre-coda norm bridge and shared sinusoidal step gating, distilled from a frozen teacher using synthetic-only student updates. Across four pretrained backbones from 27M to 1.64B parameters on TabArena-v0.1 (38 datasets, 5 folds), 4x unique-block compression transfers cleanly to decoupled predictors (TabICLv2, TabPFN-v3, TabFM): Rondo retains 97.6%-98.6% of teacher binary ROC-AUC, stays within 0.03-0.08 nats of teacher multiclass log-loss, cuts weight memory by over 70%, accelerates ICL inference by more than 2.5x, and beats default XGBoost on 28-30 of 38 datasets. Finally, we map where recurrence helps most (tight capacity budgets, billion-scale models, extended distillation) and where it hits an architectural limit (interleaved post-norm TabPFN-2.5, which improves over its K=1 control yet stays below default XGBoost).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation, pruning
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Abdoul Majid Ousseini Thiombiano, Abdelhak Bentaleb
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
