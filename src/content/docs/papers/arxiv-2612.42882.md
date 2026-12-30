---
title: "Do News-Derived Sentiment Signals Improve Bitcoin Price Forecasting? Evidence from Large Language Models"
description: "Cryptocurrency forecasting studies increasingly incorporate sentiment information, assuming that textual signals improve predictive performance."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.42882) · [PDF](https://arxiv.org/pdf/2612.42882)

## 一句话摘要

Cryptocurrency forecasting studies increasingly incorporate sentiment information, assuming that textual signals improve predictive performance.

## 为什么值得关注

待编辑增强。

## 摘要原文

Cryptocurrency forecasting studies increasingly incorporate sentiment information, assuming that textual signals improve predictive performance. However, the independent predictive value of news-derived sentiment remains insufficiently understood. This study examines the predictive utility and limitations of LLM-derived news sentiment for Bitcoin price forecasting. We construct a large-scale cryptocurrency news corpus and use two independent large language models (LLMs), DeepSeek-R1 and a quantized LLaMA 3 8B Instruct model, to generate structured sentiment representations capturing directional impact, expected timeframe, and impact intensity. These representations support qualitative analysis, quantitative classification, source-level reliability assessment, and forecasting experiments. Processed datasets and implementation code are publicly released to support reproducibility. Results show weak predictive utility for short-term Bitcoin price direction. Across 1- to 24-hour horizons, classification performance remains close to chance, with weighted F1-scores of approximately 50-51% and Cohen's kappa values near zero. Predictive reliability varies substantially across news providers, indicating that source identity matters more than model architecture or temporal filtering. Although news-informed adjustments produce modest numerical improvements in Chronos, a pretrained time-series forecasting model, Diebold-Mariano tests reveal no statistically significant forecasting gains. These findings challenge optimistic assumptions about the predictive power of news-derived sentiment in cryptocurrency markets and underscore the need for rigorous statistical validation, reproducibility, and source-aware evaluation.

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

- taxonomy keywords: quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Maryam Fakhari, Mehran Safayani
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
