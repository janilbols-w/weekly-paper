---
title: "CNMSearch: Residency-Preserving Whole-Program Compilation for Compute-Near-Memory Systems"
description: "Compute-near-memory (CNM) systems place compute units next to DRAM banks, and memory vendors now build them, from UPMEM's PIM-enabled DIMMs to Samsung's AxDIMM and SK hynix's AiMX."
---

**评分：44/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.24197) · [PDF](https://arxiv.org/pdf/2612.24197)

## 一句话摘要

Compute-near-memory (CNM) systems place compute units next to DRAM banks, and memory vendors now build them, from UPMEM's PIM-enabled DIMMs to Samsung's AxDIMM and SK hynix's AiMX.

## 为什么值得关注

待编辑增强。

## 摘要原文

Compute-near-memory (CNM) systems place compute units next to DRAM banks, and memory vendors now build them, from UPMEM's PIM-enabled DIMMs to Samsung's AxDIMM and SK hynix's AiMX. Their advantage over the host CPU depends off how much of an operator's data is already resident on the compute units that execute it, because sending that data to the device is no faster than the CPU reading it from memory. Existing compilers decide offloading separately from core allocation, and most of them tune each operator in isolation, overlooking opportunities to retain data across operators. As a result, weights may be evicted and redistributed between consecutive operators, introducing data transfers that can outweigh the benefits of computation near memory. We present CNMSearch, an MLIR-based compiler that jointly allocates device cores across the entire program, enables operators to share core groups to keep their weights resident, and offloads operators only when doing so is beneficial under the resulting allocation. To make this practical, CNMSearch estimates the latency of each operator at every core count without running it off the device, by searching a schedule space derived from the operator against a cost model that accounts for host--device transfers. We evaluate CNMSearch off a real UPMEM system across multiple workloads. On single-operator benchmarks, the kernels it generates are on average 11% faster than those of the ATiM autotuner, which measures every candidate on the device, and at worst 5% slower. On end-to-end transformer models, where OptiPIM's allocation runs at 0.11$\times$ the speed of the host CPU and PIM-LLM's keeps every layer on the host, the binaries of CNMSearch are up to 1.30$\times$ faster than the host (1.1$\times$ on average), a gain that comes mostly from running host and device concurrently.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: offloading
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Cl\'ement Fournier, Georg Maximilian Kunze, Jeronimo Castrillon, Asif Ali Khan
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
