---
title: "CoKV: Accelerating Multi-Agent Serving with KV Page Ownership"
description: "Coding agents are a fast-growing LLM serving workload."
---

**评分：42/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.23532) · [PDF](https://arxiv.org/pdf/2612.23532)

## 一句话摘要

Coding agents are a fast-growing LLM serving workload.

## 为什么值得关注

待编辑增强。

## 摘要原文

Coding agents are a fast-growing LLM serving workload. Each agent repeatedly invokes model calls over an accumulating context reusing much of the KVCache state. Serving instances typically scale throughput through data-parallel attention. However, each data-parallel rank manages private KVCache, making KVCache access expensive and non-uniform: prefix loading from host memory or storage to GPU memory is limited to a single PCIe link, and cross-rank loading often leads to cache misses and goes through a slower memory tier. With all ranks executing in lockstep, KVCache loading delays stall the whole instance and force the scheduler to trade cache affinity against computation load balance. We present CoKV, cooperative KVCache, in which all data-parallel ranks of a serving instance jointly manage the KVCache. It decouples prefix directory lookup from page storage: every rank maintains the consistent prefix directory, while each KV page is assigned one owner that stores it across memory tiers and loads it to the GPU scale-up domain (e.g., NVLink) for fast redistribution. This pools the PCIe bandwidth of all GPUs, stores each shared prefix once, thus enabling flexible request load balancing without KVCache-affinity constraints. On eight NVIDIA B200 GPUs serving GLM-5.3 with real coding-agent traces, it achieves up to 37\% higher prefill throughput and 5x lower 95th-percentile Time-To-First-Token (TTFT) than SGLang HiCache and emulated LMCache.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Zezhou Wang, Chenxingyu Zhao, Xiangyu Gao, Arvind Krishnamurthy
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
