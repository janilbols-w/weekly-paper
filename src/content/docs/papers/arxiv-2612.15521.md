---
title: "ServiceDebt: Mitigating Load-State Aliasing for Prefix-Cached Distributed LLM Inference Service"
description: "Prefix caching reduces redundant prefill computation in distributed large language model (LLM) inference services, yet routers must balance cache locality against concurrent in-flight interference."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.15521) · [PDF](https://arxiv.org/pdf/2612.15521)

## 一句话摘要

Prefix caching reduces redundant prefill computation in distributed large language model (LLM) inference services, yet routers must balance cache locality against concurrent in-flight interference.

## 为什么值得关注

待编辑增强。

## 摘要原文

Prefix caching reduces redundant prefill computation in distributed large language model (LLM) inference services, yet routers must balance cache locality against concurrent in-flight interference. Under continuous batching, routers summarizing worker load with coarse scalars suffer from load-state aliasing, mapping distinct execution states onto nearly identical values. Under matched remaining-token pressure, raising background concurrency from one to four requests increases probe time-to-first-token (TTFT) by $68\%$ ($176.3$ to $295.8$~ms). Moreover, aggregate pressure and concurrency alone cannot capture how active batches drain across upcoming iterations. We therefore propose ServiceDebt, which decouples idle cache-dependent base cost from execution-induced service debt---estimated from aggregate pressure, concurrency, remaining-work distribution, and request age---paired with an out-of-distribution fallback guard. Evaluated on vLLM against scalar token-pressure routing, ServiceDebt lowers Qwen3-8B interference-estimation mean absolute error from $175.0$ to $27.3$~ms, and reduces closed-loop p95 TTFT by $8.7\%$ and p95 end-to-end latency by up to $28.5\%$. Integrated with the prefix-aware router Preble-E2, ServiceDebt further cuts its p99 TTFT by $7.2\%$ and raises $300$-ms TTFT service-level objective attainment to $78.2\%$ (versus $69.3\%$ under token pressure).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: prefix caching
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Dihong Luo, Chaocan Xiang
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
