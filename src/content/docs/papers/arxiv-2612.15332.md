---
title: "Minute-Scale Forecasting of AI Data-Center Power and Cooling Load Using GPU-Level Telemetry"
description: "Accurate minute-scale forecasting of AI data-center power demand is important for cooling-system operation and grid coordination."
---

**评分：41/100** · AI 基础设施 > 训练与数据中心基础设施 > 能耗、成本与散热

[论文原文](https://arxiv.org/abs/2612.15332) · [PDF](https://arxiv.org/pdf/2612.15332)

## 一句话摘要

Accurate minute-scale forecasting of AI data-center power demand is important for cooling-system operation and grid coordination.

## 为什么值得关注

待编辑增强。

## 摘要原文

Accurate minute-scale forecasting of AI data-center power demand is important for cooling-system operation and grid coordination. Using GPU-level telemetry from the MIT Supercloud dataset, we show that 88% of the squared five-minute changes in aggregate GPU power arise from fluctuations within running jobs, motivating a bottom-up forecasting approach. We propose a bottom-up predictor-corrector (BUPC) framework that combines a quantile PatchTST with an adaptive cross channel corrector to forecast individual GPU power trajectories and aggregate demand. Using 30 days of telemetry and six held out test days, BUPC achieves mean absolute errors of 1.3% and 2.1% of average GPU load at 5- and 30-minute horizons, respectively. Compared with a Long Short-Term Memory (LSTM) baseline, BUPC reduces mean absolute scaled error (MASE) by 9.5% and 3.9% at these horizons and improves upon a zero-shot foundation model by 5.5% at 30 minutes. The forecasts are also evaluated using a simulated cooling plant, where improvements in GPU-load forecasting do not consistently translate into better cooling-power predictions. Adaptive conformal prediction intervals achieve approximately 90% aggregate coverage, although reliability deteriorates during synchronized GPU-power drops. These results demonstrate the potential and limitations of GPU level probabilistic forecasting for data-center power management.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: power management
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Kristian Dalland, Hannan Chen, Kyongmin Yeo, Jiri Navratil, Souma Chowdhury, Jie Zhang, Ehsan Esfahani
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
