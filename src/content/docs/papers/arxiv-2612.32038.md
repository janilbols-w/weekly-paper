---
title: "FlashUVM: Rethinking Unified Virtual Memory on CPU-GPU Superchips"
description: "Large language models (LLMs) increasingly exceed GPU memory capacity, making CPU-memory offloading an attractive approach for inference."
---

**评分：42/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.32038) · [PDF](https://arxiv.org/pdf/2612.32038)

## 一句话摘要

Large language models (LLMs) increasingly exceed GPU memory capacity, making CPU-memory offloading an attractive approach for inference.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) increasingly exceed GPU memory capacity, making CPU-memory offloading an attractive approach for inference. Unified Virtual Memory (UVM) enables transparent data migration without explicit application-level memory management. However, traditional UVM fails to exploit the high-bandwidth NVLink-C2C interconnects of emerging CPU--GPU superchips due to two fundamental mismatches: excessive software overhead relative to data transfer time and insufficient migration parallelism to utilize the available bandwidth. We present FlashUVM, a UVM-based memory-management system that combines persistent pinned CPU-memory backing with transparent demand paging for efficient LLM inference on CPU--GPU superchips. The GPU-dominated, read-mostly nature of LLM inference enables FlashUVM to trade inexpensive CPU memory capacity for reduced page-fault-handling latency. By preparing memory resources ahead of time, FlashUVM shifts expensive memory-management operations from the fault-handling critical path to initialization, fundamentally simplifying demand paging. Furthermore, FlashUVM exploits spatial locality to aggregate and pipeline migrations, and recurring page-fault patterns to anticipate future memory demands without application-level hints. Implemented on NVIDIA GH200, FlashUVM delivers an average of 3.68$\times$ the steady-state interconnect bandwidth of existing UVM-based systems and reduces time per output token by 44.4\% on average across four MoE models compared with existing baselines while running inference engines.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory, memory management, offloading
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Renjie Cai, Yanying Lin, ChengZhong Xu, Shutian Luo
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
