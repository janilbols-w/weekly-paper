---
title: "Cetus: Characterizing Energy-Efficient Multi-Tenant MoE Deployment Decisions on Limited Heterogeneous Resources"
description: "Multi-tenant serving of large language models (LLMs) on resource-constrained heterogeneous workstations can improve resource utilization and aggregate throughput, but energy-efficient resource allocation under diverse tenant latency requirements remains challenging."
---

**评分：48/100** · AI 基础设施 > 服务平台 > 多租户、SLO 与可靠性

[论文原文](https://arxiv.org/abs/2612.45601) · [PDF](https://arxiv.org/pdf/2612.45601)

## 一句话摘要

Multi-tenant serving of large language models (LLMs) on resource-constrained heterogeneous workstations can improve resource utilization and aggregate throughput, but energy-efficient resource allocation under diverse tenant latency requirements remains challenging.

## 为什么值得关注

待编辑增强。

## 摘要原文

Multi-tenant serving of large language models (LLMs) on resource-constrained heterogeneous workstations can improve resource utilization and aggregate throughput, but energy-efficient resource allocation under diverse tenant latency requirements remains challenging. Mixture-of-Experts (MoE) execution strategies distribute computation and memory differently across GPUs and CPUs, enabling flexible resource allocation and GPU sharing while expanding the deployment design space. Cetus characterizes execution strategies across ten MoE models and one dense model. Our measurements reveal that latency-optimal configurations can incur higher energy consumption and that independently optimizing tenant configurations can reduce system-wide efficiency. Across 580 deployment scenarios, Cetus compares conventional placement approaches and LLM-based agents under five levels of system knowledge, ranging from hardware and model specifications to comprehensive empirical measurements. GPU sharing reduces optimal power by at least 5\% in 36\% of power-minimizing multi-tenant scenarios. With hardware and model specifications alone, agents identify deployments within 5\% of the reference power optimum in 50--63\% of the 494 power-minimizing scenarios, compared with 39\% for both the best heuristic and exact search under estimated costs. Selectively profiling four configurations increases the near-optimal rate to 70\% at a median cost of 1.7 GPU-hours, matching or exceeding the performance of all agents without candidate-specific measurements.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 17 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: multi-tenant
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Helya Hosseini, Sanjali Yadav, Bahar Asgari
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
