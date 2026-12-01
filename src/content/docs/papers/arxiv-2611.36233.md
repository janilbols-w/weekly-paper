---
title: "Barter: Trading KV Retention for Workflow Progress in Tool-Interleaved LLM Serving"
description: "In tool-interleaved large language model (LLM) serving, workflows alternate inference with external tool execution."
---

**评分：44/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2611.36233) · [PDF](https://arxiv.org/pdf/2611.36233)

## 一句话摘要

In tool-interleaved large language model (LLM) serving, workflows alternate inference with external tool execution.

## 为什么值得关注

待编辑增强。

## 摘要原文

In tool-interleaved large language model (LLM) serving, workflows alternate inference with external tool execution. Delays across dependent calls accumulate in end-to-end job completion time (JCT). Retaining key-value (KV) state during tool waits can avoid recomputing earlier context, but occupies GPU memory that other workflows need to proceed. Under contention, serving one request may therefore require reclaiming another workflow's retained state. The challenge is to balance current progress against future recomputation while tool-return times and subsequent calls remain unknown. We present Barter, a serving system that jointly decides which request to serve and which retained KV to reclaim. Using known context and observed workflow and tool histories, Barter compares the progress each choice enables with the cost of displacing state needed by other workflows. It can select a different request or continue current execution when reclamation is too costly. In trace-driven evaluations of sequential coding-agent workflows at five arrival rates, Barter reduces 90th-percentile (P90) JCT by 3.8-19.5% relative to Continuum in all tested conditions with medium, long, or variable tool waits. Mean-JCT effects depend on workload and arrival rate; both metrics improve at every rate in the variable-wait condition.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Longji Yao, Xuan Mo, Jialun Li, Weigang Wu
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
