---
title: "Closed-Loop Routing and Reuse-Value KV Cache Management for Disaggregated Agentic LLM Serving"
description: "Multi-turn agentic workloads send long, prefix-reusable prompts separated by heavy-tailed tool execution delays."
---

**评分：48/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.48021) · [PDF](https://arxiv.org/pdf/2612.48021)

## 一句话摘要

Multi-turn agentic workloads send long, prefix-reusable prompts separated by heavy-tailed tool execution delays.

## 为什么值得关注

待编辑增强。

## 摘要原文

Multi-turn agentic workloads send long, prefix-reusable prompts separated by heavy-tailed tool execution delays. In prefill-decode (PD) disaggregated clusters with distributed DRAM and SSD key-value (KV) cache pools, routing and retention are coupled: routing determines where KV state is produced and fetched, while retention determines future prefix accessibility. Optimizing them separately causes hotspot queueing under session affinity, excessive cross-node transfers under load balancing, or premature demotion of active sessions under recency-based eviction. We jointly optimize prefill routing and tiered KV retention to maximize sustainable throughput under a tail time-to-first-token (TTFT) service-level objective (SLO). Both decisions share a structural TTFT cost model accounting for queueing backlog, wait-load overlap, multi-channel link contention, recomputation fallback, and online quantile calibration. We combine single-authority soft-holder residency and hazard-conditioned expected-savings-per-token retention with two routing policies: deadline-bounded minimum-work routing (DB-MinWork) and Erlang-C congestion-priced routing (CP-Route). Discrete-event simulations of 3- and 8-instance prefill pools using synthetic workloads and real Claude Code sessions from AgentX show that our closed-loop policies improve sustainable throughput by 1.33x-1.82x over least-loaded shared-pool dispatch, 1.49x-2.50x over sticky local caching, and 1.12x-1.26x over greedy minimum-TTFT routing. Ablations show that token hit rate (92-94%) poorly predicts tiered-pool capacity, reuse-value retention drives most throughput gains, DB-MinWork reduces cross-node KV reads by 41-54% versus CP-Route (44-60% versus minimum-TTFT), and online quality monitoring with LRU fallback protects against degraded revisit metadata.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Chaofan Ling
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
