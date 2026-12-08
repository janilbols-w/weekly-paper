---
title: "Predicting Final Model Behavior with Function Coordinates is Feasible"
description: "Forecasting a model's final performance from partial training trajectories can reduce the cost of large-scale pretraining."
---

**评分：44/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.07984) · [PDF](https://arxiv.org/pdf/2612.07984)

## 一句话摘要

Forecasting a model's final performance from partial training trajectories can reduce the cost of large-scale pretraining.

## 为什么值得关注

待编辑增强。

## 摘要原文

Forecasting a model's final performance from partial training trajectories can reduce the cost of large-scale pretraining. Existing approaches typically predict aggregate metrics such as accuracy or loss, but these metrics provide an incomplete picture of how a model will behave on individual examples. We introduce the problem of function-space endpoint forecasting: estimating a model's final predictive behavior from its partial training trajectory. We represent models through function coordinates, the predicted class distributions over a fixed evaluation set, and use a simple non-parametric estimator from analog forecasting that transfers changes in function space from similar completed runs to forecast the endpoint of an unseen run. We study 1,061 CLIP vision-encoder pretraining runs comprising over 15,500 checkpoints across 13 Vision Transformer configurations and three pretraining datasets. We find that observing as little as 20% of a new run enables strong estimates of its final predictions, both for runs sharing an architecture with previously completed models and for larger architectures forecast from smaller ones. In the matched-architecture setting, the estimator achieves approximately 0.5-0.7 nats of KL divergence from the final distributions, compared with 1.8-2.1 nats for the latest observed checkpoint. These estimates also predict aggregate and per-class accuracy competitively with direct learning-curve extrapolation, while supporting finer-grained predictions of individual class decisions and confusion matrices. Our results establish that a model's final predictive behavior can be forecast early in training, extending performance forecasting from aggregate metrics to individual examples. https://github.com/gstoica27/PredictingModelBehavior.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：George Stoica, Yashas Samaga, Ali Farhadi, Ranjay Krishna, Judy Hoffman
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/gstoica27/PredictingModelBehavior](https://github.com/gstoica27/PredictingModelBehavior)
- 阅读深度：metadata
