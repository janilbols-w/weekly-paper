---
title: "The Commitment Tail: Do In-Flight LLM Requests Need Rescue When an Edge Digital Twin Goes Stale?"
description: "Roadside and edge GPUs can serve large language model (LLM) queries for vehicles and IoT devices, with a cloud GPU for overflow."
---

**评分：38/100** · AI 基础设施 > 服务平台 > 多租户、SLO 与可靠性

[论文原文](https://arxiv.org/abs/2612.19471) · [PDF](https://arxiv.org/pdf/2612.19471)

## 一句话摘要

Roadside and edge GPUs can serve large language model (LLM) queries for vehicles and IoT devices, with a cloud GPU for overflow.

## 为什么值得关注

待编辑增强。

## 摘要原文

Roadside and edge GPUs can serve large language model (LLM) queries for vehicles and IoT devices, with a cloud GPU for overflow. A digital twin of the edge can decide which requests the edge admits. An admitted request holds the edge GPU for its whole decode, so when another job slows the GPU, rebuilding the twin repairs only later decisions. The requests already committed to the edge form what this paper calls the commitment tail. This paper (1) splits the extra service-level objective (SLO) misses after a slowdown into in-flight, detection-delay and recovery cohorts against a paired run without the slowdown, (2) adds a rescue that moves running edge requests to the cloud at each slowdown alarm, chosen by expected SLO gain per cloud dollar within a budget, and (3) evaluates both on three days of the Azure LLM inference trace with latency profiles measured on a laptop GPU, a server GPU slice and a cloud GPU. On the server edge, no request in flight at the slowdown gained an extra SLO miss in any of 18 runs, although up to 38 were in flight. At load 1, requests admitted before the slowdown alarm gained 18.8 extra misses per run, and edge requests still running at the alarm held only 3.4 of them, so the twin rescue moved no request at any budget. The twin rebuilt on alarms came within 0.8 points of cloud-only attainment at 9.8% lower cost and beat greedy admission by 3.7 points in all eight seeds. On the laptop edge greedy matched it at 5% lower cost.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: slo
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Tharun Kumar Korine Palli, Shilpa Golla
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
