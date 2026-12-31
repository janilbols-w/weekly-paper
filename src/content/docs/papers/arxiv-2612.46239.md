---
title: "Cast: Locality-Aware Co-location for Efficient Multi-Agent LLM Serving"
description: "Multi-agent systems repeatedly invoke identifiable agents over growing contexts, creating substantial opportunities for prefix KV reuse."
---

**评分：42/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.46239) · [PDF](https://arxiv.org/pdf/2612.46239)

## 一句话摘要

Multi-agent systems repeatedly invoke identifiable agents over growing contexts, creating substantial opportunities for prefix KV reuse.

## 为什么值得关注

待编辑增强。

## 摘要原文

Multi-agent systems repeatedly invoke identifiable agents over growing contexts, creating substantial opportunities for prefix KV reuse. Whether these opportunities become cache hits depends on which agents share a serving instance: their KV traffic determines prefix survival, and missed prefixes introduce prefill that delays co-located decoding. On Mixture-of-Experts models, the same grouping also determines expert-weight sharing. Therefore, agent placement changes both the work that the serving system must perform and its execution cost. We present Cast, which determines which agents to co-locate into serving-level agent groups using a cost model that jointly predicts prefix retention, missed-prefill demand, and shared step time from reusable agent profiles. Its runtime adapts placement as workloads change while preserving reusable KV. Across four multi-agent workflows, Cast reduces mean call latency by up to 44% and mean job completion time by up to 42% relative to Agentix.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Seungjae Lim, Sukmin Cho, Sumin Lee, Youngjin Kwon
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
