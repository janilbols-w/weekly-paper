---
title: "Don't Model the Price, Model the Investors: Price Forecasting through Agent Role Learning with On-Policy Distillation"
description: "To date, there is limited theoretical justification to show that there exists any reliable way to reason over market information to forecast asset prices."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.37390) · [PDF](https://arxiv.org/pdf/2611.37390)

## 一句话摘要

To date, there is limited theoretical justification to show that there exists any reliable way to reason over market information to forecast asset prices.

## 为什么值得关注

待编辑增强。

## 摘要原文

To date, there is limited theoretical justification to show that there exists any reliable way to reason over market information to forecast asset prices. In this work, we propose a new paradigm by forecasting prices by modeling investor behavior in response to market information. RoleCast represents the market as investor archetypes, trains an LLM agent to simulate each archetype's portfolio actions from real-life 13F disclosures, and aggregates these actions into simulated market demand that can yield price forecasts through a closed-form equation. Imitating real investors poses two challenges: investor mandates are private, leaving no direct supervision for specifying agent roles, and the reasoning behind disclosed actions is unobservable, leaving only a sparse reward per decision. RoleCast tackles these in two stages: it searches generated candidate role personas for the one whose optimized agent best reproduces the archetype's disclosed decisions, then uses this agent as a teacher that grades every token of a student's own reasoning traces, providing dense feedback on its thinking process. Experiments on U.S. equities show that RoleCast outperforms state-of-the-art reasoning LLMs that forecast prices directly.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Kelvin J. L. Koa, Ziling Liu, Yuncong Liu, Zhengxi Qian, Shengqiong Wu, Michael Wooldridge, Ke-Wei Huang
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
