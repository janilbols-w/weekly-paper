---
title: "Spatiotemporal Heat Demand Analysis and Regional Transformer-Level Load Disaggregation for Heat Pumps: Case Study of Styria, Austria"
description: "Heat pump systems recover heat from diverse sources, contributing to reduced CO2 emissions and improved energy efficiency."
---

**评分：39/100** · AI 基础设施 > 训练与数据中心基础设施 > 能耗、成本与散热

[论文原文](https://arxiv.org/abs/2612.32620) · [PDF](https://arxiv.org/pdf/2612.32620)

## 一句话摘要

Heat pump systems recover heat from diverse sources, contributing to reduced CO2 emissions and improved energy efficiency.

## 为什么值得关注

待编辑增强。

## 摘要原文

Heat pump systems recover heat from diverse sources, contributing to reduced CO2 emissions and improved energy efficiency. In Austria, complex Alpine topography and regional weather variability affect the timing and magnitude of heat pump demand. Simultaneous heat pump operation can increase peak loads, making electrical demand estimation relevant to distribution grid planning and operation. However, direct measurement of individual heat pump loads at scale is limited by data privacy regulations and metering costs. This work develops a regional-scale framework for transformer-level heat pump load disaggregation in an Austrian province. First, a spatiotemporal analysis of more than 450,000 buildings quantifies regional variations in heating demand and energy efficiency across construction periods. Heat demand profiles are simulated using demandlib and converted into heat pump electrical load profiles using corresponding coefficient of performance (COP) values. The simulated profiles serve as target sequences for supervised learning from hourly transformer-level net loads and auxiliary features. A multi-level Mixture of Clustered Experts (MoCE) framework is proposed to account for regional and temporal demand variability. XGBoost, LSTM-based Encoder--Decoder, and adapted BERT4NILM experts are evaluated across 14 regional clusters comprising 36 transformers against their globally trained counterparts using four-fold forward-chaining cross-validation. MoCE-based architectures achieve or share the lowest MAE and RMSE in 13 of the 14 clusters while capturing regional heating demand variability, including in regions where global models exhibit limited predictive capabilities. The results indicate that MoCE improves the estimation of heat pump electrical demand from aggregated transformer-level net loads across different learning architectures.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: energy efficiency
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Adil Mukhtar, Thomas Schneidergruber, Florian Sebastian Kienhoefer, Felix C. A. Auer, Thomas Klatzer, Johannes Scholz, Gerald Schweiger
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
