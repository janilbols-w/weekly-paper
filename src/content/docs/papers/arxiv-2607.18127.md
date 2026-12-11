---
title: "ClouDens: Operational Context-Aware Anomaly Detection for Large-scale Cloud System Monitoring"
description: "With the rapid growth in scale and complexity, monitoring Large-scale Cloud Systems (LCSs) has become increasingly challenging, requiring reliable anomaly detection to maintain service availability."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2607.18127) · [PDF](https://arxiv.org/pdf/2607.18127)

## 一句话摘要

With the rapid growth in scale and complexity, monitoring Large-scale Cloud Systems (LCSs) has become increasingly challenging, requiring reliable anomaly detection to maintain service availability.

## 为什么值得关注

待编辑增强。

## 摘要原文

With the rapid growth in scale and complexity, monitoring Large-scale Cloud Systems (LCSs) has become increasingly challenging, requiring reliable anomaly detection to maintain service availability. Modern LCSs generate high-dimensional multivariate telemetry with complex spatio-temporal dependencies and severe sparsity. We first characterize telemetry from the IBM Cloud Console platform and then propose ClouDens, an operational context-aware anomaly detection framework for monitoring LCSs. ClouDens combines domain-guided feature decomposition, operational-context graph construction from telemetry metadata, sparsity-aware modeling, Spatio-Temporal Graph Neural Network (STGNN)-based forecasting, and subset-level ensembling. We evaluate ClouDens on the IBM Cloud Telemetry Dataset using A3T-GCN and BigST as representative STGNN forecasting backbones, and compare them with two temporal-only baselines, GRU and Anomaly Transformer. On the 5xx count subset, the best configuration achieves a NAB score of 22.95 under the Reward Low FN profile, more than twice the 11.05 of the strongest temporal-only baseline, while also improving VUS-PR. Our analysis further shows that the effects of operational-context modeling, sparsity imputation, and forecasting-backbone selection depend on the telemetry subset, while ensemble detection trades broader anomaly coverage for more false alarms. These findings provide practical guidance for designing and benchmarking anomaly detection solutions for LCS monitoring.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 13 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: sparsity
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Thu T. H. Doan, Mohammad Saiful Islam, Andriy Miranskyy, Ngoc-Thanh Nguyen, Rogardt Heldal, Patrizio Pelliccione
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
