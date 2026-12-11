---
title: "Latency Tolerant Integration of High-Bandwidth Flash for Capacity-Intensive LLM Inference on a Single GPU"
description: "Large Language Models (LLMs) have outgrown the memory of the GPUs that serve them, with recent Mixture-of-Experts (MoE) models requiring up to 5.8x the memory capacity of state-of-the-art GPUs."
---

**评分：42/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](http://arxiv.org/abs/2612.17137v1) · [PDF](https://arxiv.org/pdf/2612.17137v1)

## 一句话摘要

Large Language Models (LLMs) have outgrown the memory of the GPUs that serve them, with recent Mixture-of-Experts (MoE) models requiring up to 5.8x the memory capacity of state-of-the-art GPUs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large Language Models (LLMs) have outgrown the memory of the GPUs that serve them, with recent Mixture-of-Experts (MoE) models requiring up to 5.8x the memory capacity of state-of-the-art GPUs. While High-Bandwidth Flash (HBF) closes this gap through 16x the density of High-Bandwidth Memory (HBM), it does so at 100-1000x higher read latency and lower bandwidth. Prior work hides this latency through prefetching, but the GPU's cores remain exposed to HBF and thus are bound by its reduced bandwidth. To this end, we propose HBFetch, a heterogeneous memory architecture that stores the experts of an MoE model in HBF, keeps write-heavy data (e.g., the key-value cache) in HBM and migrates the experts selected by each layer to HBM shortly before their use. As a result, the GPU's cores read exclusively from HBM, providing the capacity of HBF at the bandwidth and latency of HBM. HBFetch relies on the insight that MoE decoder layers leave sufficient HBM bandwidth idle to migrate the experts of the next layer while the current layer executes. To leverage this idle bandwidth, HBFetch introduces two key mechanisms: copy lists, which allow data-dependent migrations to be triggered by the GPU (i.e., without involving the host) while sustaining the full bandwidth of HBF, and interference-aware memory scheduling, which minimizes the interference of migration writes with the memory requests of the GPU's cores. HBFetch therefore enables a single GPU to serve up to 5.8x larger models at 15 to 52 tokens per second, improving decode throughput by a geometric mean of 1.21x over back-end prefetching, 1.17x over a naive copy engine and 7.96x over expert offloading over PCIe.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: offloading
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Hakam Atassi, Noa Zilberman, Amro Awad
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
