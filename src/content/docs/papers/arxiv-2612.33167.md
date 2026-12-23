---
title: "Model as Inference Advisor: Leveraging LLM Semantics for Agentic KV Cache Scheduling"
description: "Agentic workloads powered by Large Language Models (LLMs) are becoming increasingly critical; however, their long contexts and concurrent executions generate massive key-value (KV) caches, imposing severe GPU memory pressure."
---

**评分：49/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.33167) · [PDF](https://arxiv.org/pdf/2612.33167)

## 一句话摘要

Agentic workloads powered by Large Language Models (LLMs) are becoming increasingly critical; however, their long contexts and concurrent executions generate massive key-value (KV) caches, imposing severe GPU memory pressure.

## 为什么值得关注

待编辑增强。

## 摘要原文

Agentic workloads powered by Large Language Models (LLMs) are becoming increasingly critical; however, their long contexts and concurrent executions generate massive key-value (KV) caches, imposing severe GPU memory pressure. To alleviate this bottleneck, hierarchical KV cache offloading and scheduling are imperative. Existing scheduling policies typically rely on request histories or agent importance, without fully distinguishing task-specific return behavior within the same tool. This semantic ambiguity can cause scheduling mismatches that underutilize hierarchical storage resources and degrade response latency. To bridge this gap, we propose Model as Inference Advisor (MIA), a novel inference system that leverages the LLM itself to expose performance-relevant task semantics as structured hints, enabling highly efficient hierarchical cache management. Experiments on Terminal-Bench demonstrate that MIA reduces mean time to first token (TTFT) and mean job completion time (JCT) by up to 28.7% and 9.1%, respectively, relative to the vLLM baseline.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 8 |
| rigor | 11 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zewen Huang, Xiangwen Zhuge, Yingkun Hu, Zheng Yang, Yunhao Liu
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
