---
title: "umt: Allocation-Aware RDMA Transport and Zero-Staging Characterization for Unified-Memory Accelerator SoCs"
description: "Unified-memory accelerator systems place compute and I/O behind one physical memory pool, yet network transports for distributed AI still assume discrete-memory servers."
---

**评分：48/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.44428) · [PDF](https://arxiv.org/pdf/2612.44428)

## 一句话摘要

Unified-memory accelerator systems place compute and I/O behind one physical memory pool, yet network transports for distributed AI still assume discrete-memory servers.

## 为什么值得关注

待编辑增强。

## 摘要原文

Unified-memory accelerator systems place compute and I/O behind one physical memory pool, yet network transports for distributed AI still assume discrete-memory servers. Because every network transfer must cross memory registration, the local memory bus, and the network interface, we audit those assumptions along three axes on a unified-memory testbed. First, allocation type replaces physical location as the network accessibility boundary. Second, concurrent transfers compete directly with compute for shared memory bandwidth and capacity. Third, endpoint network engines cap throughput well below link capacity. Guided by these three findings, we design and open-source umt (https://github.com/li-ch/umt), a lean userspace RDMA transport operating under fixed resource budgets. umt supports framed collectives alongside one-sided cache transfers with explicit GPU-ready completion. Because unified memory lets the GPU write directly into network-registered allocations, umt eliminates intermediate staging copies and lifts end-to-end transfer throughput by 28% over staged pipelining. In disaggregated LLM serving, umt reduces mean time to first token by 9.2% over kernel TCP on the staged path. Finally, our prototype placing the serving KV cache directly in registered host memory confirms functional feasibility while exposing a 3.5 to 3.7% decode latency penalty, highlighting an open systems tradeoff between copy elimination and real attention latency.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 11 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Li Chen
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/li-ch/umt](https://github.com/li-ch/umt)
- 阅读深度：metadata
