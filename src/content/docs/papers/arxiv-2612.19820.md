---
title: "SpecSched: A Coordinated Speculative Decoding Control Plane for Multi-Agent Workflows on Edge GPUs"
description: "Agentic workflows run as DAGs of dependent LLM calls, increasingly on a single on-device GPU where only a handful of calls are active at once and speculative decoding turns idle compute into lower latency."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.19820) · [PDF](https://arxiv.org/pdf/2612.19820)

## 一句话摘要

Agentic workflows run as DAGs of dependent LLM calls, increasingly on a single on-device GPU where only a handful of calls are active at once and speculative decoding turns idle compute into lower latency.

## 为什么值得关注

待编辑增强。

## 摘要原文

Agentic workflows run as DAGs of dependent LLM calls, increasingly on a single on-device GPU where only a handful of calls are active at once and speculative decoding turns idle compute into lower latency. Existing systems size its key knob, the per-step verification budget, locally -- per call or per batch -- for token throughput or per-request latency. On a workflow this is the wrong objective: a join waits for its slowest branch, and co-running workflows that share every decoding step suffer unequal slowdowns or lose their priority. Serving workflow-level goals is hard because they are defined over whole workflows while budgets are committed every decoding step: scoring an allocation forward would mean knowing which branch turns out critical and searching every later step. We present SpecSched, a speculation control plane that solves this backwards: it asks what one more verified token is worth to the serving objective and propagates that worth back to the decision at hand. The resulting score, a candidate's marginal workflow benefit, is global in meaning yet evaluated within the current step, and the objective enters only as chain-rule weights, so one greedy allocator serves completion time, priority, and fairness. Built on llama.cpp, SpecSched shortens mean workflow completion time by 1.22x-1.24x over EAGLE-3 on RTX 5090 and DGX Spark, comes within 4.8% of a hindsight-optimal schedule, and cuts high-priority and worst-case slowdowns by up to 54% and 48%.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Tianao Li, Yizhou Luo, Yanbo Wang, Yuxuan Wang, Chen Chen, Qinbin Li, Shixuan Sun, Quan Chen, Minyi Guo
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
