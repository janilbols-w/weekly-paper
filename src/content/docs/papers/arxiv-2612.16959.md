---
title: "Time-Series Foundation Models for Pre-Season Yield Forecasting in Data-Sparse Sub-Saharan Africa"
description: "Early warning of harvest failure is central to famine prevention, but the official subnational yield estimates that anchor food-security monitoring in Sub-Saharan Africa are short, irregular, and noisy, and the agencies that most need forecasts can least afford to build them."
---

**评分：42/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](http://arxiv.org/abs/2612.16959v1) · [PDF](https://arxiv.org/pdf/2612.16959v1)

## 一句话摘要

Early warning of harvest failure is central to famine prevention, but the official subnational yield estimates that anchor food-security monitoring in Sub-Saharan Africa are short, irregular, and noisy, and the agencies that most need forecasts can least afford to build them.

## 为什么值得关注

待编辑增强。

## 摘要原文

Early warning of harvest failure is central to famine prevention, but the official subnational yield estimates that anchor food-security monitoring in Sub-Saharan Africa are short, irregular, and noisy, and the agencies that most need forecasts can least afford to build them. Time-series foundation models (TSFMs) promise forecasting without model fitting: a frozen pretrained checkpoint, run on a CPU. We present, to our knowledge, the first zero-shot evaluation of TSFMs on such data: 1,104 maize, sorghum, and millet yield series from 15 countries (HarvestStat-Africa), under a leakage-free rolling-origin protocol (4,152 one-step forecasts, 2019-2024) comparing ten checkpoints from four families against local, global, tabular, and climatological baselines. Three TSFM families lead every time-series baseline on typical error for every crop (relative MAE 0.658-0.664 vs. 0.679), a 2-3% margin that is suggestive rather than decisive and does not extend to RMSE, which ties or trails the best baseline (0.42 vs. 0.42 t/ha for maize, 0.35 vs. 0.34 for sorghum, 0.37 vs. 0.35 for millet). TabPFN on lag features matches them (0.664): the gain comes from pretrained priors, and the TSFM interface removes the feature pipeline. A lightly fine-tuned 48M checkpoint is the best history-only model (relative MAE 0.653, RMSE 0.38 t/ha), and among units that keep reporting, the 205M model best ranks bottom-quintile harvests (AUROC 0.742). The advantage holds only one year ahead; once within-season satellite covariates exist, TabPFN with them is best overall (0.632), while zero-shot covariate conditioning fails. For pre-season risk profiling, a frozen or lightly fine-tuned checkpoint is a defensible default for a small team.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Abdoul Aziz Bonkoungou, Abdoul Kader Kaboré, Jacques Klein, Tegawendé F. Bissyandé
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：[https://github.com/azizYaaba/tsfm-yield-africa](https://github.com/azizYaaba/tsfm-yield-africa)
- 阅读深度：metadata
