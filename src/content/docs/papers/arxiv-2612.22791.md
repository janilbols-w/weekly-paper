---
title: "Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents"
description: "Robot-Use Agents (RUAs) control physical manipulators by coupling vision-language models with 3D perception APIs and executable code."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.22791) · [PDF](https://arxiv.org/pdf/2612.22791)

## 一句话摘要

Robot-Use Agents (RUAs) control physical manipulators by coupling vision-language models with 3D perception APIs and executable code.

## 为什么值得关注

待编辑增强。

## 摘要原文

Robot-Use Agents (RUAs) control physical manipulators by coupling vision-language models with 3D perception APIs and executable code. Existing RUAs, however, treat RGB-D back-projections and execution feedback as exact point estimates. Under realistic depth calibration drift, sensor noise, or mask dropouts, even online-RL-trained models suffer steep drops in success rate and fall into repetitive empty-grasp loops. We introduce \textbf{Bayesian-RUA}, a posterior-guided, model-agnostic epistemic control layer that operates without simulator ground truth or episode resets. In \textbf{Phase~1} (zero training), a Bayesian controller runs four unified primitives through a thin harness adapter: Step-0 1D mixture depth calibration, five-mode discrete failure tracking, failure-gated Bayesian Experimental Design for active wrist verification, and local GP-UCB grasp search with M-open escalation. In \textbf{Phase~2} (optional post-training), we expose compact \texttt{[BayesState]} telemetry and adapt open-weight backbones with KL-anchored Bayesian Advantage-Weighted Regression (B-AWR). Across \textbf{1,992 paired simulation episodes} spanning Fast-RUA (4B, 9B, 27B-RL) on LIBERO-PRO and RoboCasa~365 plus zero-training transfer to PyRUA-Lean, Bayesian-RUA raises 27B-RL Hard-Drift success from 45.8\% to 79.2\% ($+33.3$\,pp, $p=0.0215$) with zero clean regression, enables 4B Phase~2 distillation to match 6.75$\times$ larger 27B-RL on clean tasks (70.8\%) while outperforming it by $+11.1$\,pp on degraded RGB-D, and boosts PyRUA-Lean 3D pick-and-place by $+20.4$\,pp ($p=0.0347$). Code is available at https://github.com/DataArcTech/Bayesian-RUA

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Xiaojun Wu, Cehao Yang, Chengjin Xu, Jia Li, Jian Guo
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/DataArcTech/Bayesian-RUA](https://github.com/DataArcTech/Bayesian-RUA)
- 阅读深度：metadata
