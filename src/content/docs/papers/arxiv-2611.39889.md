---
title: "DynaDrive-Bench: Evaluating LLM Driving Agents on User Experience in a Dynamic City"
description: "LLM driving agents manage a user's driving day: when to leave, how to route, where to park or charge, and how to adapt."
---

**评分：41/100** · AI 基础设施 > 服务平台 > 可观测性与 Benchmark

[论文原文](https://arxiv.org/abs/2611.39889) · [PDF](https://arxiv.org/pdf/2611.39889)

## 一句话摘要

LLM driving agents manage a user's driving day: when to leave, how to route, where to park or charge, and how to adapt.

## 为什么值得关注

待编辑增强。

## 摘要原文

LLM driving agents manage a user's driving day: when to leave, how to route, where to park or charge, and how to adapt. Existing benchmarks judge them like navigators, checking static plans or trip-by-trip completion. Yet users care how the whole day goes as the city changes. We introduce DynaDrive-Bench on LivingCity, a data-calibrated, minute-level simulator over real urban road networks. Traffic, crashes, parking and charger queues, energy, and user requests evolve independently and respond to the agent under driver-level partial observability. Each stressed bilingual day is scored directly from execution, with no LLM judge. Completion is only the floor; the score prices time, lateness, and money against a same-day full-information reference. Evaluating eight LLM agents shows that static plans break down in execution, while high completion masks poor user experience. Agents finish errands but waste user time, reroute unproductively, and most often fail on tomorrow's energy. Guided by these findings, we propose SimAct, a simulate-before-acting baseline that consistently improves performance. Together, LivingCity, DynaDrive-Bench, and SimAct offer a reproducible testbed and direction for user-centered driving agents in changing cities.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 3 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: observability
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jingjie Hu, Lei Li, Jiayi Su, Runmin Cong, Cong Zhang, Wencheng Han
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
