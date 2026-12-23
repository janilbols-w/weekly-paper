---
title: "Towards Understanding and Analyzing Agentic AI Execution: A CPU-Centric Perspective"
description: "Agentic AI systems extend the capabilities of large language models (LLMs) by interleaving reasoning with external tool calls."
---

**评分：43/100** · AI 基础设施 > 训练与数据中心基础设施 > 能耗、成本与散热

[论文原文](https://arxiv.org/abs/2511.00739) · [PDF](https://arxiv.org/pdf/2511.00739)

## 一句话摘要

Agentic AI systems extend the capabilities of large language models (LLMs) by interleaving reasoning with external tool calls.

## 为什么值得关注

待编辑增强。

## 摘要原文

Agentic AI systems extend the capabilities of large language models (LLMs) by interleaving reasoning with external tool calls. While GPUs perform most of the computation during LLM inference, CPUs execute local tools and support inference serving. As concurrency increases, these activities can compete for the same CPU cores, leaving the GPU waiting for tool results or for the host to dispatch model calls. Because the GPU continues to draw power while waiting, CPU contention can both limit throughput and increase GPU energy per task. We present a CPU-centric characterization of agentic AI serving. We first classify agentic workflows by their degree of parallelism, use of feedback, and orchestration. Guided by this classification, we profile five representative workloads on two CPU-GPU systems with Intel x86 (Sys 1) and NVIDIA Grace Arm (Sys 2) hosts. We measure end-to-end latency and separately profile the CPU time and microarchitectural behavior of tools and inference serving. We then vary CPU allocation and concurrency to study their impact on throughput and energy per task. Our experiments link CPU bottlenecks and contention to provisioning and energy efficiency. Bottleneck: with one task in flight, CPU-based tools can account for over half of end-to-end latency, while vLLM serving consumes 27-64% of host CPU time. Contention: Reserving two of eight cores for vLLM shifts contention to tools, lowering throughput by 7% for the Theorem-Proving Agent and 26% for the Web-Augmented Agent. Provisioning: across all five workloads with 64 tasks in flight on Sys 2, 8 to 32 cores per GPU suffice to sustain at least 95% of the 72-core throughput. Efficiency: For each of the five workloads, the concurrency that minimizes vLLM serving CPU time per task also minimizes execution-induced (active) energy per task on both the CPU socket and GPU.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: energy efficiency
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ritik Raj, Souvik Kundu, Ishita Vohra, Hong Wang, Tushar Krishna
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
