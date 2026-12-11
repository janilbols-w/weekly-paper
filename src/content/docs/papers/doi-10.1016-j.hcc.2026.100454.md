---
title: "An Uncertainty-Aware Decision Framework for Academic Risk Prediction Using Conformal Prediction"
description: "Early identification of students at risk is an important yet inherently uncertain decision-making support task."
---

**评分：39/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.09113) · [PDF](https://arxiv.org/pdf/2612.09113)

## 一句话摘要

Early identification of students at risk is an important yet inherently uncertain decision-making support task.

## 为什么值得关注

待编辑增强。

## 摘要原文

Early identification of students at risk is an important yet inherently uncertain decision-making support task. Standard machine learning (ML) models often produce overconfident predictions, which can lead to misallocated resources or missed opportunities for timely intervention. This paper presents an uncertainty-aware decision framework for academic risk prediction that integrates ML models, probability calibration, and Conformal Prediction (CP) to provide statistically reliable predictions with formal coverage guarantees. The framework is evaluated on the Open University Learning Analytics (OULA) dataset, formulating student performance as a temporal four-class classification problem (Inadequate, Deficient, Satisfactory, and Excellent) beginning at only 8% of the semester duration. To improve the reliability of predictive probabilities, we investigate two post-hoc calibration techniques, Temperature Scaling and Dirichlet Calibration, prior to constructing conformal prediction sets. Experimental results demonstrate progressively improved predictive performance throughout the semester. At the earliest checkpoint of day 20 (8% completion), the proposed framework achieves an F1-score of 0.573 for the Inadequate class, increasing to 0.910 by day 140 (54% completion), while the Deficient class improves from 0.372 to 0.749. At a significance level of $\alpha = 0.1$, the framework maintains class-conditional coverage of at least 88% across all performance categories from the very first checkpoint. As additional evidence becomes available, prediction sets transition from larger uncertainty sets to high-confidence singleton predictions, enabling calibrated, uncertainty-aware decision support and providing a principled foundation for human-in-the-loop academic interventions.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Anca Muresan, Mihaela Cardei, Ionut Cardei
- 发布：2026-12-05；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
