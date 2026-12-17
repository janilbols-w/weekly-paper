---
title: "Reviving Persistent Memory in the AI Era: Characterization and Guidelines for CXL-PCM"
description: "Modern applications demand a memory tier that simultaneously offers large capacity, high speed, low cost, and persistence."
---

**评分：48/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.24477) · [PDF](https://arxiv.org/pdf/2612.24477)

## 一句话摘要

Modern applications demand a memory tier that simultaneously offers large capacity, high speed, low cost, and persistence.

## 为什么值得关注

待编辑增强。

## 摘要原文

Modern applications demand a memory tier that simultaneously offers large capacity, high speed, low cost, and persistence. Intel Optane has already demonstrated the unique value of persistent memory (PMem) as storage-class memory between DRAM and SSD. Meanwhile, compute express link (CXL) has emerged as a cache-coherent interconnect that decouples memory from compute; it enables diverse memory media in a CXL memory pool, opening a new architectural path for PMem. However, migrating non-volatile memories from DDR to CXL fundamentally changes the access path, controller design, and persistence boundary; the resulting performance characteristics, software assumptions, and application positioning all require re-examination on real hardware. This paper presents an in-depth characterization of a real CXL-PCM device, with comparisons to DDR-DRAM, DDR-PCM (Optane), and CXL-DRAM. We reveal key characteristics in access granularity, latency composition, and bandwidth scalability arising from the interplay between CXL interconnect and PCM medium properties. We find that CXL fundamentally alters persist-barrier overhead, invalidating several Optane-oriented programming assumptions. We evaluate CXL-PCM across three representative scenarios: persistent applications designed for Optane, HPC and cloud applications under CXL-oriented tiered memory management, and LLM inference with KV cache offloading in the AI era. Finally, we develop a cost-per-effective-GB model that quantifies the cost-efficiency boundary of CXL-PCM and identifies workloads which benefit most from the unique combination of large capacity, low cost, and non-volatility of CXL-PCM.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 13 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: memory management, memory pool, offloading
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yanjing Wang, Lizhou Wu, Hanzhi Xun, Yang Ou, Zicong Wang, Dezun Dong, Wei Chen, Zhiguang Chen, Yinjin Fu, Mingche Lai, Nong Xiao
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
