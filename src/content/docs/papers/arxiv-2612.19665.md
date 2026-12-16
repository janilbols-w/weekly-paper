---
title: "Delay-Aware Online Distillation Scheduling for Continual Adaptation of Edge LLMs"
description: "Large language models (LLMs) are deployed on resource-constrained edge devices that adapt to evolving tasks with only limited, delayed supervision from powerful cloud models."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.19665) · [PDF](https://arxiv.org/pdf/2612.19665)

## 一句话摘要

Large language models (LLMs) are deployed on resource-constrained edge devices that adapt to evolving tasks with only limited, delayed supervision from powerful cloud models.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) are deployed on resource-constrained edge devices that adapt to evolving tasks with only limited, delayed supervision from powerful cloud models. Existing cloud-edge LLM systems rely on direct cloud inference or treat adaptation as offline, leaving continuous online adaptation under such constraints unexplored. To enable long-horizon adaptation of edge LLMs, we formulate cloud-edge collaborative reasoning as an online on-policy distillation (OPD) problem, where the edge model learns from cloud supervision and determines distillation triggering and burst duration under exogenous delay, limited budgets, and evolving tasks. We analyze consecutive distillation steps and show that the net benefit is non-monotone, arising from diminishing gains from optimization saturation, delay-induced staleness that scales down each step's effective gain, and continual forgetting. We prove that this yields a minimum-cost finite optimal distillation horizon per burst, characterize it in closed form as a decreasing function of the cloud response delay, and establish a delay-dependent critical per-burst budget below which the horizon scales with the budget and above which it saturates. We develop an online distillation scheduler with hard budget feasibility on every sample path. Experiments on real LLM reasoning tasks validate our theoretical findings and demonstrate improved long-term performance.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Wenhao Yuan, Chenchen Lin, Jian Chen, Jinfeng Xu, Shuo Yang, Zewei Liu, Edith Cheuk Han Ngai
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
