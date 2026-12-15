---
title: "Predicting Neural Network Accuracy from Early Training: Activation-Based Taylor Importance and Input Redundancy"
description: "Designing a neural network involves training many candidates to find the one that performs best, which is time-consuming and computationally expensive."
---

**评分：44/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.17505) · [PDF](https://arxiv.org/pdf/2612.17505)

## 一句话摘要

Designing a neural network involves training many candidates to find the one that performs best, which is time-consuming and computationally expensive.

## 为什么值得关注

待编辑增强。

## 摘要原文

Designing a neural network involves training many candidates to find the one that performs best, which is time-consuming and computationally expensive. We ask whether a cheap internal measurement from the first three training epochs improves prediction of final accuracy beyond early accuracy alone. The measurement we study, activation-based Taylor importance, estimates to first order how much the training loss would change if each activation of a layer were removed individually, and averages these estimates over the layer. On the independent NAS-Bench-201 benchmark, adding Taylor to the early accuracies of a language-model predictor lowers the mean absolute error (MAE) by 23.7-26.6%, and all six primary tests survive joint Holm correction; on the full test cohorts, Spearman rank correlation rises by 0.19-0.22. The gain is not specific to the language model: gradient-boosted trees given Taylor also improve on all five metrics on all three NAS-Bench-201 datasets. On the LEMUR corpus, where Taylor was selected as the best of seven layer statistics, it lowers RMSE from 9.09 to 8.47 and MAE on targets of at least 20% from 6.51 to 6.01 accuracy points; a nested, architecture-grouped evaluation with the prompt and learning rate selected on training folds lowers MAE from 7.08 to 6.81 over 1139 held-out records. Added on top of the network's loss and confidence, Taylor improves 14 of 15 metric-dataset pairs. Measuring Taylor takes 0.49 seconds per checkpoint, about 0.35% of a training epoch. Code to reproduce all tables and figures: https://github.com/trisrota-commits/LAYER-ANALYSIS

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Trisrota Bose, Radu Timofte, Dmitry Ignatov
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/trisrota-commits/LAYER-ANALYSIS](https://github.com/trisrota-commits/LAYER-ANALYSIS)
- 阅读深度：metadata
