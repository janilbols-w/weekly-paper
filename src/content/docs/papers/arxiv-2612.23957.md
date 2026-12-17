---
title: "PACE: PCIe Arbitration for Co-located GPU Execution"
description: "High GPU demands and expenses cause operators to frequently co-locate applications to improve GPU utilization."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.23957) · [PDF](https://arxiv.org/pdf/2612.23957)

## 一句话摘要

High GPU demands and expenses cause operators to frequently co-locate applications to improve GPU utilization.

## 为什么值得关注

待编辑增强。

## 摘要原文

High GPU demands and expenses cause operators to frequently co-locate applications to improve GPU utilization. There is currently no effective method to arbitrate the PCIe link, which connects the GPU and CPU, across applications --- a critical point of contention when applications use large CPU memory to store data and stream across PCIe. We present PACE, PCIe Arbitration for Co-located Execution, which divides PCIe bandwidth across concurrent GPU applications. Arbitrating PCIe is difficult, as GPU-initiated accesses to CPU memory are fine-grained loads/stores indistinguishable from GPU memory accesses, and CPU-initiated transfers must adhere to stream semantics. PACE consists of two parts, PACE-GPU and PACE-CPU, managing accesses from the GPU and CPU, respectively, and handling the intricacies of each. PACE-GPU gates GPU-initiated accesses using credits and a few monitor GPU threads that arbitrate bandwidth at microsecond scales. PACE-CPU uses a server process that arbitrates PCIe requests while preserving CUDA stream semantics, splitting large transfers into smaller chunks so a high-priority copy never waits long behind a lower-priority one. We provide a library interposer and an LLVM recompilation pass using taint tracking, allowing integration with applications without manual code rewriting. PACE lets a latency-critical DLRM inference engine co-locate with a GNN training framework while staying within the required SLO, improving p50 and p99 inference latencies by 1.9X and 3.8X compared to MPS co-location. PACE also improves the throughput of an offloaded LLM inference framework by 73% when co-located with a PCIe-intensive process, reaching within 5% of isolated performance.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 16 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Aditya K Kamath, Arvind Krishnamurthy, Simon Peter
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
