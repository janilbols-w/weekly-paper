---
title: "SALT: Fail-Fast Session Admission for Prefix-Cached LLM Serving under Overload"
description: "Supercomputing centers and GPU clusters now operate LLM inference services for thousands of users, and agentic applications send them long, multi-turn sessions."
---

**评分：44/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.11196) · [PDF](https://arxiv.org/pdf/2612.11196)

## 一句话摘要

Supercomputing centers and GPU clusters now operate LLM inference services for thousands of users, and agentic applications send them long, multi-turn sessions.

## 为什么值得关注

待编辑增强。

## 摘要原文

Supercomputing centers and GPU clusters now operate LLM inference services for thousands of users, and agentic applications send them long, multi-turn sessions. Prefix caching makes these sessions cheap but forces a node's GPU memory to hold both the running requests and the cache that accelerates them. This coupling makes a serving node metastable: a short overload can collapse vLLM, leaving cache hits and goodput at zero long after the load subsides. Capping the active sessions prevents the collapse, but existing session-level controllers park the sessions they cannot admit. We show in a queueing model that parking turns a transient overload into a lasting backlog, whereas rejecting excess sessions at their first request confines its after-effect to the sessions already admitted. We present SALT (Session Admission via Life Tables), a session-level admission control scheme for unmodified vLLM that decides once per session, at its first request, and never rejects a turn of an admitted session. SALT sizes its session window without tuning: it budgets each session at its lifetime-average KV-cache footprint, learned online in a life table, plus a Gaussian margin. In 23 overload runs, SALT never collapses, whereas vLLM's default scheduler collapses in 22. SALT improves goodput after an overload by 6.7x over vLLM's default scheduler and by 33% over Mooncake-style request rejection. Compared with the parking of CONCUR and Basin, it starts 2.5-3.4x as many sessions within the first-token latency objective.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jie Dai, Meng Hao, Weizhe Zhang, Jiaxi Li, Hongwei Yang, Hui He, Desheng Wang
- 发布：2026-12-07；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
