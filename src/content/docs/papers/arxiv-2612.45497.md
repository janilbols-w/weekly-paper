---
title: "Where Conversations Wait: Return-Aware KV Cache Placement for LLM Serving in LEO Networks"
description: "With limited ground gateway connectivity, low Earth orbit satellites could run large language models for users beyond terrestrial coverage."
---

**评分：38/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.45497) · [PDF](https://arxiv.org/pdf/2612.45497)

## 一句话摘要

With limited ground gateway connectivity, low Earth orbit satellites could run large language models for users beyond terrestrial coverage.

## 为什么值得关注

待编辑增强。

## 摘要原文

With limited ground gateway connectivity, low Earth orbit satellites could run large language models for users beyond terrestrial coverage. Follow-ups can reuse the key-value (KV) cache from earlier turns. After a satellite handover, a follow-up may reach one satellite while its cache remains on another. Migrating the KV cache at every handover can move it repeatedly before reuse, consuming inter-satellite bandwidth. Fetching it on follow-up arrival increases the time to first token (TTFT). To address this issue, we propose Return-Aware State Placement (RASP), which decides when and where to move the idle cache. RASP estimates return times from observed pauses and maps them to access windows. Using load forecasts, it selects the predicted access satellite or a one-hop neighbor. If that satellite lacks the cache, RASP initiates a direct transfer at turn end, skipping placement on intermediate access satellites. In trace-driven simulations of a Starlink-like constellation, RASP transfers 58.0% and 10.2% less idle-cache data than migration at every handover under periodic re-selection and sticky handover, respectively. It raises service-level objective attainment from 85.08% to 99.15% and from 85.84% to 99.08%. Compared with fetching on arrival, turn-end placement lowers median follow-up TTFT but increases P75-P95 TTFT and idle-cache traffic.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 5 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Shuyang Li, Qiang Wu, Ran Wang, Jie Hao, Hao Liu, Hongke Zhang, Jiawen Kang
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
