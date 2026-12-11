---
title: "Octopus: Unlocking SSD Parallelism for Sparse KVCache Retrieval"
description: "The key-value (KV) cache has become the dominant contributor to memory consumption in large language model (LLM) inference."
---

**评分：52/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2603.17803) · [PDF](https://arxiv.org/pdf/2603.17803)

## 一句话摘要

The key-value (KV) cache has become the dominant contributor to memory consumption in large language model (LLM) inference.

## 为什么值得关注

待编辑增强。

## 摘要原文

The key-value (KV) cache has become the dominant contributor to memory consumption in large language model (LLM) inference. Although offloading KVCache from GPU high-bandwidth memory (HBM) to CPU DRAM alleviates device memory pressure, DRAM remains capacity-limited and costly for large, persistent workloads. Solid-state drives (SSDs) provide a cost-effective alternative, but naive SSD-based paging is fundamentally bandwidth-bound due to limited PCIe throughput and per-device bandwidth constraints. In this paper, we observe that KVCache activations in real-world workloads exhibit strong and stable correlations. We term this phenomenon KVCache Co-Activation, where accessing a KV entry is often accompanied by a recurring set of other KV entries. Leveraging this property, we present Octopus, an SSD-based KVCache offloading system that converts bandwidth-bound single-device access into parallel I/O across multiple SSDs. Specifically, Octopus clusters co-activated KV entries offline and distributes the resulting clusters across SSDs using graph-based placement with selective replication to maximize parallel bandwidth. At runtime, Octopus performs load-balanced cluster retrieval and dynamically adapts clustering and caching decisions to sustain high bandwidth utilization under evolving access patterns. Evaluations show that Octopus improves serving throughput by 1.42x and effective bandwidth utilization by 2.67x. The code is available at https://github.com/omnimind-ai/Octopus.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 16 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: offloading
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Tuowei Wang, Liyun Chu, Ruwen Fan, Ju Ren
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/omnimind-ai/Octopus](https://github.com/omnimind-ai/Octopus)
- 阅读深度：metadata
