---
title: "An Adaptive Physics-Guided Framework for Lithium-Ion Battery Temperature Forecasting"
description: "Accurate forecasting of lithium-ion battery temperature is essential for proactive thermal management and safe battery operation."
---

**评分：40/100** · AI 基础设施 > 训练与数据中心基础设施 > 能耗、成本与散热

[论文原文](https://arxiv.org/abs/2611.41213) · [PDF](https://arxiv.org/pdf/2611.41213)

## 一句话摘要

Accurate forecasting of lithium-ion battery temperature is essential for proactive thermal management and safe battery operation.

## 为什么值得关注

待编辑增强。

## 摘要原文

Accurate forecasting of lithium-ion battery temperature is essential for proactive thermal management and safe battery operation. However, existing approaches may inadequately capture historical operating information, inter-variable dependencies, and variations across battery cells. This study proposes an adaptive physics-guided framework for battery surface temperature forecasting. A second-order equivalent circuit model (ECM) with hysteresis and an extended Kalman filter (EKF) estimates the state of charge, polarisation voltages, and hysteresis state. These physically interpretable states complement measured current, voltage, and temperature with historical electrical information. An inverted Transformer (iTransformer) and a gated recurrent unit (GRU) jointly capture inter-variable dependencies and temporal dynamics. Low-rank adaptation (LoRA) enables parameter-efficient online adaptation using only previously observed temperature targets. The framework is evaluated on two experimental datasets comprising LCO and NMC batteries under diverse loading profiles and ambient temperatures from 5 to 45 degrees Celsius. At prediction horizons of 10, 100, and 300 s, the adaptive framework achieves root mean squared errors of 0.0491, 0.1703, and 0.5867 degrees Celsius on the LCO dataset and 0.0065, 0.1037, and 0.2556 degrees Celsius on the NMC dataset, respectively. It significantly outperforms all evaluated learned baselines at all three horizons on the LCO dataset and at the 10 s horizon on the NMC dataset. These findings demonstrate the potential of integrating physics-guided state representation, channel-temporal learning, and online adaptation for battery temperature forecasting.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 13 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: thermal management
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Khoa Tran, Phone Wai Yan Moe, Tri Le
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
