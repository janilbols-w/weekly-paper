---
title: "Mind the Gap: Minimizing Bubbles in Pipeline-Parallel LLM Serving"
description: "Whether accelerators are connected by PCIe or NVLink, serving a model that outgrows a tightly coupled accelerator group requires pipeline parallelism (PP), yet pipeline bubbles keep PP from turning its communication advantage into throughput."
---

**评分：45/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2611.36722) · [PDF](https://arxiv.org/pdf/2611.36722)

## 一句话摘要

Whether accelerators are connected by PCIe or NVLink, serving a model that outgrows a tightly coupled accelerator group requires pipeline parallelism (PP), yet pipeline bubbles keep PP from turning its communication advantage into throughput.

## 为什么值得关注

待编辑增强。

## 摘要原文

Whether accelerators are connected by PCIe or NVLink, serving a model that outgrows a tightly coupled accelerator group requires pipeline parallelism (PP), yet pipeline bubbles keep PP from turning its communication advantage into throughput. We target four types of bubbles, across stages, microbatches, memory, and the prefill/decode (P/D) handoff, and show that the levers serving engines already expose (layer partitioning, prefill chunk size, speculative draft length, request admission, and prefill microbatching) each move more than one bubble and interact, so tuning them in isolation leaves throughput unclaimed. We present Headway, which co-optimizes these levers: it selects the layer partition offline because repartitioning is computationally costly. It jointly schedules chunk size and draft length online under TTFT and TPOT guards and coordinates request admission and prefill microbatching in P/D-disaggregated serving. On replayed coding-agent sessions with two models, Headway improves token throughput over state-of-the-art pipeline-parallel serving systems by 17.5% on average (up to 32.6%) in co-located serving and by 19.2% in disaggregated serving, while reducing mean time between output tokens by 17.6% at comparable time-to-first-token latency.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 13 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Youhe Jiang, Yi Xu, Haoran Wu, Zhan Shu, Ehsan K. Ardestani, Adnan Aziz
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
