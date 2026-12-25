---
title: "Characterizing and Optimizing LLM Serving on Chiplet GPUs"
description: "The transition from monolithic to chiplet-based GPUs challenges conventional LLM serving optimizations."
---

**评分：48/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.39729) · [PDF](https://arxiv.org/pdf/2612.39729)

## 一句话摘要

The transition from monolithic to chiplet-based GPUs challenges conventional LLM serving optimizations.

## 为什么值得关注

待编辑增强。

## 摘要原文

The transition from monolithic to chiplet-based GPUs challenges conventional LLM serving optimizations. Modern serving systems overlook physically distributed compute, memory, and I/O resources, causing performance anomalies during concurrent computation and communication. Diagnosing these anomalies is challenging because interference spans chiplet boundaries and depends on transfer direction, concurrency, synchronization, and placement. Existing solutions lack visibility into cross-chiplet interactions, overlook physical resource boundaries, or fail to isolate shared resources. In this paper, we conduct a systematic characterization of chiplet GPUs under concurrent computation and communication, identifying four architectural root causes: cross-die synchronization, shared I/O contention, physical link asymmetry, and insufficient die-level isolation. Based on these findings, we propose three design guidelines for chiplet-aware LLM serving: selecting resource-efficient transports according to physical datapaths, coordinating execution through hardware-aware queue placement and synchronization management, and respecting physical resource boundaries through topology-aware placement and die-level partitioning. We build a chiplet-aware serving system atop vLLM and evaluate disaggregated prefill-decode serving across four LLMs ranging from 30B to 671B parameters on an eight-GPU MI300X server. Our prototype achieves up to 5.08x the throughput and 16.3x lower tail latency of colocated serving, while eliminating observed runtime crashes under tensor-parallel serving.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Chihan Cui, Yang Zhou, Ming Liu
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
