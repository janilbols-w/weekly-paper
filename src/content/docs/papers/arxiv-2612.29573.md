---
title: "Time Series Foundation Models Can Be Effective Forecasters for Irregular Time Series"
description: "Time series foundation models (TSFMs) offer strong zero-shot forecasting across domains."
---

**评分：38/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.29573) · [PDF](https://arxiv.org/pdf/2612.29573)

## 一句话摘要

Time series foundation models (TSFMs) offer strong zero-shot forecasting across domains.

## 为什么值得关注

待编辑增强。

## 摘要原文

Time series foundation models (TSFMs) offer strong zero-shot forecasting across domains. Their ability to transfer without task-specific training makes them attractive for sparse irregular forecasting, yet they are typically applied to regularly sampled sequences. Inspired by temporal point process modeling, we study an inference-time event-sequence interface that represents each observed event by its value and inter-event interval, enabling frozen TSFMs to produce next-event value and timing forecasts without regular-grid imputation. On 85 Time-IMM series from nine dataset families, the event-sequence interface achieves lower normalized value MAE and MSE than regular-grid interfaces for each of the five evaluated TSFMs; both errors are also lower in 8 of 9 dataset families. Both interfaces use the same frozen TSFM checkpoint and are evaluated on the same held-out examples, providing evidence that the input interface can be an important performance bottleneck for frozen TSFMs on irregular time series. Compared with four trained irregular baselines, frozen TSFMs using the event-sequence interface achieve lower next-event value and timing errors. On seven EasyTPP datasets, frozen TSFMs using the event-sequence interface provide competitive next-event timing forecasts relative to TPP baselines trained on each dataset. Together, the results show that frozen TSFMs can effectively forecast sparse irregular time series through the event-sequence interface.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Chin-Chia Michael Yeh, Minghua Xu, Leo Arnal, Mukul Goyal, Jingze Sun, Yuhan Ellen Song, Surya Vamsi Kurella, Aravind Padmasanan, Udaya Prasad Vakalapudi, Abhinav Ayush, Praneet Pabolu, Kristal Curtis, Joseph Ross, Abhinav Mathur, Liang Gou
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
