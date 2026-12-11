---
title: "LigerMoE: Efficient Expert Parallelism via Warp-Specialized Communication-Compute Fusion"
description: "State-of-the-art large language models rely on Mixture-of-Experts (MoE) layers to scale model capacity while maintaining computational efficiency."
---

**评分：38/100** · AI 基础设施 > 集群与资源系统 > 网络、RDMA 与互联

[论文原文](https://arxiv.org/abs/2612.13720) · [PDF](https://arxiv.org/pdf/2612.13720)

## 一句话摘要

State-of-the-art large language models rely on Mixture-of-Experts (MoE) layers to scale model capacity while maintaining computational efficiency.

## 为什么值得关注

待编辑增强。

## 摘要原文

State-of-the-art large language models rely on Mixture-of-Experts (MoE) layers to scale model capacity while maintaining computational efficiency. At scale, MoE models rely on expert parallelism, whose efficiency is limited by many small expert matrix multiplications and expensive all-to-all communication. To address these bottlenecks, we present persistent, fused MoE kernels for both the forward and backward passes that leverage warp specialization to overlap communication with computation. The kernels use remote direct memory access (RDMA) to access data on remote GPUs without bidirectional sender-receiver coordination, while preallocated symmetric buffers support CUDA Graph execution without requiring a predefined per-expert token capacity. On the Qwen3-30B-A3B MoE model, our forward kernel achieves 35% and 129% higher throughput than the strongest available baselines on 8xH200 and 8xB200 GPUs, respectively. For the backward pass, our method improves throughput by 4% and 58% on the same systems. In end-to-end BF16 training on 8xH100 GPUs, our implementation reduces training step time by 57% while retaining higher-precision intermediate computations than Megatron's default MoE implementation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: rdma
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jari Kolehmainen, Chun-Mao Lai, Vaibhav Jindal, Autinn Au-Yeung, Chen Zhu, Arup De, Yiming Yue
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
