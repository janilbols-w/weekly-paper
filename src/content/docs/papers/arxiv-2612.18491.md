---
title: "Elements to Blocks: Extending RISC-V Vector Memory Operations for Efficient Indexed-Block Accesses"
description: "Indexed-block accesses, where each index identifies a contiguous sequence of elements in memory rather than a single element, arise in data-intensive workloads such as graph processing and LLM inference employing contextual sparsity and vector quantization."
---

**评分：50/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.18491) · [PDF](https://arxiv.org/pdf/2612.18491)

## 一句话摘要

Indexed-block accesses, where each index identifies a contiguous sequence of elements in memory rather than a single element, arise in data-intensive workloads such as graph processing and LLM inference employing contextual sparsity and vector quantization.

## 为什么值得关注

待编辑增强。

## 摘要原文

Indexed-block accesses, where each index identifies a contiguous sequence of elements in memory rather than a single element, arise in data-intensive workloads such as graph processing and LLM inference employing contextual sparsity and vector quantization. Efficient support for this access pattern requires block-granular indexed addressing with contiguous transfers across configurable block lengths. However, memory operations in vector ISAs, including Arm SVE, Intel AVX2, and RVV, are not tailored to this access pattern: existing element-wise indexed operations fail to exploit intra-block contiguity, repeated contiguous accesses incur per-block address-generation overhead, and indexed-segment operations impose restrictive segment sizes and register layouts. Leveraging RVV's extensibility, we propose indexed-block memory operations that transfer blocks of contiguous elements with configurable length between indexed memory locations and consecutive regions of a vector register group. To support the extension, we implement a block-aware vector load/store unit and compare indexed-block operations against optimized kernels that emulate the same access pattern using conventional RVV memory instructions. By sweeping block length, memory bandwidth and access latency, we identify the operating regimes in which indexed-block operations provide performance benefits and expose the microarchitectural factors that limit their gains. We integrate the extension into two open-source RVV processors spanning compact and scalable high-performance designs, and evaluate representative indexed-block workloads, achieving 1.22-8.32x speedup over optimized RVV baselines using conventional memory instructions. Implemented in TSMC 7 nm technology, the extension incurs 2.40% to 3.96% vector-unit area overhead without introducing a new critical timing path, while improving energy efficiency by 1.06-7.50x.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 16 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: sparsity
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Bowen Wang, Diyou Shen, Chi Zhang, Angelo Garofalo, Luca Benini
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
