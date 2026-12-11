---
title: "CARTA: Coordinating Session Admission, Context Compaction, and Cache Eviction for Memory-Constrained LLM Agent Serving"
description: "Batch agent workloads run concurrent multi-step sessions on a shared serving engine, overlapping tool execution with model inference."
---

**评分：40/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.14381) · [PDF](https://arxiv.org/pdf/2612.14381)

## 一句话摘要

Batch agent workloads run concurrent multi-step sessions on a shared serving engine, overlapping tool execution with model inference.

## 为什么值得关注

待编辑增强。

## 摘要原文

Batch agent workloads run concurrent multi-step sessions on a shared serving engine, overlapping tool execution with model inference. The growing prefix caches limit concurrency under a fixed GPU memory budget: admitting too many sessions can trigger repeated cache eviction followed by context recomputation, leading to throughput collapse. Context compaction reduces per-session memory footprints to enable higher concurrency, but the modified contexts may no longer match cached prefixes, triggering KV state recomputation. We present CARTA, which leverages anticipated context reductions to guide session admission and cache eviction decisions ahead of actual context compaction. The harness generates a compaction plan for each idle session by selectively masking older tool results, weighing the cumulative token savings across future requests against the expected cost of recovering the masked results. Admission control dynamically adjusts the concurrency cap based on the projected post-compaction memory footprints of idle sessions. The eviction policy selects idle sessions by weighing the immediate memory reclaimed through eviction and the sustained memory savings from compaction against the expected re-prefill cost. The engine applies a compaction plan at prefix lookup only if it preserves all reusable cached tokens. We implement CARTA on vLLM. In memory-constrained SWE-bench replays, CARTA improves mean request throughput by 14-32% over Concur, an adaptive admission controller for agent serving. In a separate model-in-the-loop study of 106 continuations from 49 SWE-bench Verified tasks, CARTA reduces cumulative context tokens by 36% while incurring only a marginal decrease in the continuation resolution rate (71.7% versus 72.6% without compaction).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yanhang Shi, Jian Li, Yong Liu
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
