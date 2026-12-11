---
title: "DModel: Scheduling Communication-Computation Overlap for Hybrid-Parallel Foundation Model Training"
description: "Modern foundation models combine mixture-of-experts (MoE) layers, diverse attention mechanisms, multimodal encoders, and million-token contexts."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.15224) · [PDF](https://arxiv.org/pdf/2612.15224)

## 一句话摘要

Modern foundation models combine mixture-of-experts (MoE) layers, diverse attention mechanisms, multimodal encoders, and million-token contexts.

## 为什么值得关注

待编辑增强。

## 摘要原文

Modern foundation models combine mixture-of-experts (MoE) layers, diverse attention mechanisms, multimodal encoders, and million-token contexts. Training them requires fast architectural iteration and high cluster throughput. Exposed communication stalls computation, while overlapped collectives can contend with computation for streaming multiprocessors (SMs). We present DModel, a distributed training framework that jointly schedules communication and memory transfers across data, expert, and context parallelism. It combines FSDP2 with prefetched SM-free all-gather and low-SM multi-buffered reduce-scatter over a unified memory pool, pipelined and megakernel expert parallelism, dependency-aware asynchronous context parallelism, and contention-aware offloading with selective activation checkpointing. DModel configures parallelism layouts externally and routes custom kernels through a configurable dispatcher, keeping model definitions independent of backend optimizations. On Nex N3-266B, DModel achieves 97.7% weak scaling efficiency and 94.8% strong scaling efficiency from 256 to 1,024 GPUs. It scales models up to 744B parameters to 1M-token sequences on 256 GPUs while retaining 74.9% to 85.6% of their 8K throughput. On 256 to 1,024 GPUs, DModel delivers 2.13 to 2.14 times the throughput of TorchTitan and 2.58 to 2.64 times that of Megatron-LM on Nex N3-266B. In steady-state traces, it sustains 94.2% compute-stream utilization with only 0.79% exposed communication. DModel has powered the pretraining of Nex N3-30B and Nex N3-266B and the post-training of Nex N2.6.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: memory pool, offloading, unified memory
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Zhixin Wang, Junwei Chen, Lantian Zhang, Hanning Wang, Zhaocheng Li, Yaling Liang, Shun Ye, Ruihang Zhang, Tianyi Zhou, Kang Yu, Xiaohe Hu, Siyuan Feng
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
