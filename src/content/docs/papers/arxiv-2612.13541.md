---
title: "dLLMSlice: Elastic SM Partitioning and Layer-Preemptible Refresh for Diffusion LLM Serving"
description: "Diffusion large language models (dLLMs) generate text through iterative token refinement."
---

**评分：42/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.13541) · [PDF](https://arxiv.org/pdf/2612.13541)

## 一句话摘要

Diffusion large language models (dLLMs) generate text through iterative token refinement.

## 为什么值得关注

待编辑增强。

## 摘要原文

Diffusion large language models (dLLMs) generate text through iterative token refinement. With block-wise key-value (KV) caching, inference alternates between expensive full-context Refresh operations and lightweight Reuse steps. Existing serving systems share a GPU temporally between these phases, causing Reuse to stall behind long Refreshes. Spatial isolation mitigates blocking, but non-preemptible Refresh execution limits idle resource reclamation and delays higher-priority Refreshes. We present dLLMSlice, a serving system enabling elastic spatial GPU sharing between Refresh and Reuse. Its key mechanism, LayerRefresh, executes Refresh one Transformer layer at a time, enabling preemption and streaming multiprocessor (SM) reallocation without recomputing completed layers. Either phase can reclaim idle SMs. A work-aware scheduler prioritizes Refreshes by estimated remaining work across output blocks, with wait-based priority promotion. We evaluate LLaDA-8B and Dream-7B across three workloads on an NVIDIA A100, and LLaDA-8B on an L40S. At 80% latency service-level objective (SLO) attainment, dLLMSlice increases serving capacity over Sangam by 7-30% on the A100 and 5-30% on the L40S, and by up to 30% over work-aware Sangam. Under high load on the A100, goodput improves by 15-45% over Sangam, with tail-latency increases of at most 3% on two workloads and up to 19% on long-context summarization, reducible by tuning priority promotion. Layer-granular execution introduces no additional approximations, incurs at most 0.2% overhead in isolated Refresh measurements, and produces bitwise-identical logits in verification runs. By increasing serving capacity per GPU, dLLMSlice can reduce GPU requirements for high-performance computing (HPC) facilities by up to 23% compared with Sangam, assuming linear scaling across independent serving replicas.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Mona Moghadampanah, Adib Rezaei Shahmirzadi, Farhana Amin, Dimitrios S. Nikolopoulos
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
