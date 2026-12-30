---
title: "Vulformer: Memory-Adaptive LLM Inference through Joint Buffer Resizing and CPU-GPU Execution"
description: "Large language model (LLM) inference on commodity GPUs requires efficient allocation of limited video memory (VRAM) between key-value (KV) caches and computational workspaces, whose relative demands change during inference."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.43328) · [PDF](https://arxiv.org/pdf/2612.43328)

## 一句话摘要

Large language model (LLM) inference on commodity GPUs requires efficient allocation of limited video memory (VRAM) between key-value (KV) caches and computational workspaces, whose relative demands change during inference.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model (LLM) inference on commodity GPUs requires efficient allocation of limited video memory (VRAM) between key-value (KV) caches and computational workspaces, whose relative demands change during inference. Existing approaches to dynamic GPU memory reconfiguration include virtual memory management (VMM) and physical relocation of individually managed pages. We propose a memory-adaptive inference architecture that dynamically resizes both KV caches and computational workspaces by physically relocating variable-sized contiguous buffers without relying on application-controlled VMM or requiring the buffers to be organized into pages. This allows execution width to adapt to changing memory availability. By protecting memory regions and capacity required by outstanding execution rights, the proposed architecture also enables buffer reconfiguration while independent inference continues. When GPU memory is insufficient, individual layers' KV caches can be demoted to host memory, where the CPU performs the corresponding attention computations. To maintain GPU utilization during CPU attention, the architecture supports out-of-order layer execution across independent requests. We implement these techniques in Vulformer, a Vulkan-based inference engine, and evaluate them on GPUs from two different vendors. Experiments demonstrate dynamic redistribution of VRAM between workspaces and KV caches, successful execution of individual requests whose KV caches exceed available GPU memory capacity, and continued GPU execution during CPU attention. In a matched two-GPU workload, concurrent buffer maintenance reduces total execution time by 22.6% relative to globally synchronized maintenance.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory, memory management
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Naoki Shibata
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
