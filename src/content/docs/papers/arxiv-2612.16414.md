---
title: "FuseFlow: Mega Kernel system for General and Efficient Computation and Communication Overlapping"
description: "Tensor parallelism (TP) is widely adopted in large language model (LLM) distributed inference to satisfy the strict latency requirement."
---

**评分：41/100** · AI 基础设施 > 集群与资源系统 > 网络、RDMA 与互联

[论文原文](http://arxiv.org/abs/2612.16414v1) · [PDF](https://arxiv.org/pdf/2612.16414v1)

## 一句话摘要

Tensor parallelism (TP) is widely adopted in large language model (LLM) distributed inference to satisfy the strict latency requirement.

## 为什么值得关注

待编辑增强。

## 摘要原文

Tensor parallelism (TP) is widely adopted in large language model (LLM) distributed inference to satisfy the strict latency requirement. However, TP introduces communication overhead up to 20%, even with NVLink, a high-speed GPU interconnect. Existing decomposition- and fusion-based approaches typically overlap individual communication operations with adjacent general matrix multiplication (GEMM). This pairwise scope leaves communication exposed when GEMMs are short or intervening operators (e.g., topk in MoE) prevent direct fusion. Additionally, normalization, which can instead be fused into the AllReduce operation, remains on the critical path under such fusion. To address this issue, we propose FuseFlow, a general and efficient mega kernel for both dense and MoE models that jointly fuses GEMM, communication, and normalization. FuseFlow employs a producer-consumer pipeline with rank-interleaved swizzling and adopts chunk-level communication to address the granularity mismatch between GEMM and normalization. To make chunk configuration fine-tuning feasible under an exponential search space, FuseFlow identifies performance-critical chunks and prunes unproductive search branches. FuseFlow also designs a kernel-duration simulator to predict execution time under candidate configurations, enabling FuseFlow to select efficient configurations at $O(s)$ level. Experimental data shows that FuseFlow achieves up to 1.84$\times$ speedup through overlapping and up to 1.31$\times$ higher throughput in end-to-end inference.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: interconnect
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Mingjun Zhang, Shuyong Zhu, Ruohai You, Yanmin Jia, Xiaohe Hu, Han Zhang, Ping Zhang, Ruya Gu, Yujun Zhang
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
