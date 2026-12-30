---
title: "Thrashing in the KV Cache: Load Control for Multi-Agent LLM Serving"
description: "Within a year, agentic traffic has grown from a minority to most of the tokens served on large language model (LLM) platforms."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.45137) · [PDF](https://arxiv.org/pdf/2612.45137)

## 一句话摘要

Within a year, agentic traffic has grown from a minority to most of the tokens served on large language model (LLM) platforms.

## 为什么值得关注

待编辑增强。

## 摘要原文

Within a year, agentic traffic has grown from a minority to most of the tokens served on large language model (LLM) platforms. A client handles each user request by sending several calls to an LLM. Together, these calls form a multi-agent task. A planner call divides the work among parallel worker calls, and a final call combines their outputs. The serving engine, vLLM, stores each call's attention keys and values in GPU memory. These form the key-value (KV) cache. When the KV cache runs out, vLLM preempts a running call and frees its KV cache. vLLM must later recompute the discarded cache, which delays final calls. To address this, prior work modifies the serving engine to reorder calls by priority, but this does not reduce the memory that tasks in flight need. Other work bounds how many agents run at once (admission). However, we found no study comparing per-call priority and admission on multi-agent tasks, whose final call must wait for all worker calls. Our key insight is that where a task waits matters under KV-cache pressure. A task in flight holds KV cache and needs even more for its final call, while one waiting at the client holds none. In this paper, we compare four knobs on unmodified vLLM, including both remedies. We also introduce Cardea, which caps the number of tasks in flight based on the KV cache size and each task's KV footprint, the cache space the task needs. Under bursty arrivals with 2 GiB of KV cache, we compare Cardea with first-come, first-served (FCFS) scheduling. Cardea raises the share of tasks meeting all latency targets by an average of 20.5 percentage points across eight workload seeds. Cardea cuts vLLM's preemptions by 97%, so a task in flight spends up to 39% less time inside vLLM. We will release the code for Cardea and our load generator.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache, kv-cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Reza Sajjadinasab, Xiteng Yao, Martin Herbordt
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
