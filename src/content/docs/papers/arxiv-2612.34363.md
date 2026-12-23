---
title: "Co-Optimizing Compute and Network for Fast KV Cache Migration Across LLM Agents"
description: "Multi-agent large language model (LLM) services often share long contexts from one specialized model to another."
---

**评分：47/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.34363) · [PDF](https://arxiv.org/pdf/2612.34363)

## 一句话摘要

Multi-agent large language model (LLM) services often share long contexts from one specialized model to another.

## 为什么值得关注

待编辑增强。

## 摘要原文

Multi-agent large language model (LLM) services often share long contexts from one specialized model to another. Recomputing the receiver's key-value (KV) cache repeats prefix work, but existing state-of-the-art migration methods repair the cache only on the receiver and leave sender compute idle. We present \solution, which co-schedules sender compute, network transfer, and receiver compute to achieve high-performance KV cache migration. At each layer, \solution chooses direct KV reuse, sender-side projection, receiver-side projection, or receiver recomputation. Cache-Ready Operation Selection and Scheduling (CROSS) profiles unsafe choices, searches route assignments using measured costs, and validates complete plans end to end against a task-score gate. It returns the minimum-latency validated plan within the screened space under the profiled cost model. We implement \solution on vLLM and evaluate it on a two-node cluster with 16 A100-80GB GPUs using nine model pairs from 0.5B to 70B parameters and 10 to 400 Gbps links. At 100 Gbps, \solution reduces time to first token (TTFT) by up to 80.7\% relative to the state-of-the-art methods. Across 21 cases spanning seven model pairs and three datasets, \solution loses at most 2.1\% in absolute task score, while KV projection weights use at most 0.04\% of GPU memory.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zixuan Chen, Haiping Wang, Yuxin Qi, Zirui Wan, Hao Wang, Hao Mei
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
