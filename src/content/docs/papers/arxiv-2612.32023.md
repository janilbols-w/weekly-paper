---
title: "Infmem: Unified and Adaptive Memory Management for LLM Inference"
description: "With growing model sizes and context lengths, inference for large language models (LLMs) in memory-limited settings is increasingly important."
---

**评分：47/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.32023) · [PDF](https://arxiv.org/pdf/2612.32023)

## 一句话摘要

With growing model sizes and context lengths, inference for large language models (LLMs) in memory-limited settings is increasingly important.

## 为什么值得关注

待编辑增强。

## 摘要原文

With growing model sizes and context lengths, inference for large language models (LLMs) in memory-limited settings is increasingly important. Current serving engines statically allocate memory across model weights, KV cache and activations, and use a static offloading policy when memory is limited. Because different workloads have different optimal memory allocations and offloading policies, static memory configuration leads to significant performance loss when serving variable workloads. We analyze the tradeoffs inherent to LLM inference memory allocation and present Infmem, a unified memory management system that dynamically offloads and reallocates engine memory to achieve up to 6.14x performance gain over the base inference engine.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 20 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: memory management, offloading, unified memory
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yufei Gao, Shaoting Feng, Yi Pan, Kan Zhu, Ziren Wang, Baris Kasikci, Stephanie Wang
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
