---
title: "Evaluating Parallelism Strategies in LLM Inference via Performance Modeling and Benchmarking"
description: "Large language models (LLMs) are increasingly important for agentic and scientific computing workflows."
---

**评分：48/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.17570) · [PDF](https://arxiv.org/pdf/2612.17570)

## 一句话摘要

Large language models (LLMs) are increasingly important for agentic and scientific computing workflows.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) are increasingly important for agentic and scientific computing workflows. With large open-weight models exceeding the aggregate HBM capacity of a single GPU-based node, inference deployments often span multiple nodes over heterogeneous interconnects. Choosing the appropriate parallelization strategy is crucial for efficient hardware utilization and optimal performance. However, this is challenging because the configuration space grows combinatorially and the compute, memory, and communication bottlenecks vary across inference phases, workloads, and model architectures. Consequently, multi-node inference performance remains poorly characterized on current-generation HPC systems. Our work addresses this gap by conducting a large-scale empirical study of multi-node LLM inference on two TOP500 supercomputers. Using vLLM, we evaluate combinations of tensor, pipeline, data, and expert parallelism for dense and mixture-of-experts models across a range of workloads. We develop a performance model based on KV-cache capacity and communication costs to explain the empirical trends. The results reveal the key throughput and latency bottlenecks, which we distill into observations that guide HPC and ML researchers deploying LLM inference.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 15 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Prajwal Singhania, Emir Gencer, Abhinav Bhatele
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
