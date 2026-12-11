---
title: "GuardMem: A Risk-Aware Gated Long-Term Memory System for IoT Edge Agents"
description: "Constrained by memory, Internet of Things (IoT) edge hubs and smart home gateways typically host a single 2B-4B small language model (SLM) process for both interactive queries and background memory maintenance."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](http://arxiv.org/abs/2612.12439v1) · [PDF](https://arxiv.org/pdf/2612.12439v1)

## 一句话摘要

Constrained by memory, Internet of Things (IoT) edge hubs and smart home gateways typically host a single 2B-4B small language model (SLM) process for both interactive queries and background memory maintenance.

## 为什么值得关注

待编辑增强。

## 摘要原文

Constrained by memory, Internet of Things (IoT) edge hubs and smart home gateways typically host a single 2B-4B small language model (SLM) process for both interactive queries and background memory maintenance. This setting faces three bottlenecks: compact models drop details and conflate permanent rules with temporary exceptions during free-form rewriting; cold utterances waste scarce idle compute while unguarded misclassifications corrupt downstream answers; and lightweight inference engines cannot be interrupted mid-prefill, causing background tasks to block bursty foreground queries. We present GuardMem, a risk-aware gated long-term memory system for IoT edge agents. Online writes append immutable raw logs and a hot buffer without model calls, while a bi-temporal state table tracks permanent replacement, temporary exceptions, coexisting facts, and tentative plans via raw-log pointers and merges scoped snapshots at read time. During idle cycles, GuardMem filters cold streams using causal mention frequency and write-time conflict priors, and gates state commits via per-model calibrated first-token log-probability margins. At the execution layer, dual-slot isolation and exact integer-token chunked prefill enable kernel-free foreground yielding with zero recomputation. Across 1.5B-3.8B quantized backbones, GuardMem outperforms lossy baselines on LongMemEval-S, improves semantic conflict accuracy by 20.7-27.6 percentage points over deterministic replacement, recalls 73.8% of active conflicts at 25% budget with 4.3% cold pass-through, and reduces Jetson AGX Orin 30W foreground TTFT P95 to 637.1 ms (54.5%-82.7% lower than blocking baselines) within 1.33 GiB peak memory.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantized
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Pengfeng Song, Yanan Gao
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv；Venue：未确认
- 代码：[https://github.com/sungkites/GuardMem](https://github.com/sungkites/GuardMem)
- 阅读深度：metadata
