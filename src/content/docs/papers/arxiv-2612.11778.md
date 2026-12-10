---
title: "A Large-Scale Characterization of Human-Driven Agentic Workloads"
description: "Coding agents are becoming a rapidly growing source of LLM inference traffic, yet their workload characteristics remain poorly understood."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.11778) · [PDF](https://arxiv.org/pdf/2612.11778)

## 一句话摘要

Coding agents are becoming a rapidly growing source of LLM inference traffic, yet their workload characteristics remain poorly understood.

## 为什么值得关注

待编辑增强。

## 摘要原文

Coding agents are becoming a rapidly growing source of LLM inference traffic, yet their workload characteristics remain poorly understood. Existing workload studies primarily focus on general LLM traffic, thus providing limited insight into the behavior of agentic workloads. In this work, we aim to bridge this gap by studying 3.7 months of production traffic from FreeInference, spanning 209B input tokens and 12K sessions across 13 agent harnesses, revealing workload properties hidden through traditional request-centric studies of LLM serving. Our analysis shows that most agentic sessions are long-lived, consisting of bursts of LLM-tool loops separated by long user idle periods. Contexts grow substantially but are mostly cached, while outputs remain short, causing cache reads to dominate token volume and API cost. Active session latency is dominated by tool execution, yet tool parallelism remains uncommon. Prefix reuse is disrupted by long user idle periods and context mutations performed by the harnesses. We find that a 15-minute KV-cache retention time captures most practical reuse, while longer retention times provide diminishing returns at substantially higher storage cost. The trace and analysis pipeline used in this work are available at https://github.com/HarvardMadSys/freeinference_agentic_trace.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：William Nixon, Muxin Tian, Yunjia Zheng, Haryadi S. Gunawi, Juncheng Yang
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/HarvardMadSys/freeinference_agentic_trace](https://github.com/HarvardMadSys/freeinference_agentic_trace)
- 阅读深度：metadata
