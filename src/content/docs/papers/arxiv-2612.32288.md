---
title: "ElasticSched: SLO-Aware Spatio-Temporal Scheduling for Concurrent Edge GPU Inference"
description: "Edge GPUs increasingly host concurrent deep neural network (DNN) inference applications in separate processes, but GPU contention can cause individual inference requests to miss the latency deadlines specified by their service-level objectives (SLOs)."
---

**评分：46/100** · AI 基础设施 > 服务平台 > 多租户、SLO 与可靠性

[论文原文](https://arxiv.org/abs/2612.32288) · [PDF](https://arxiv.org/pdf/2612.32288)

## 一句话摘要

Edge GPUs increasingly host concurrent deep neural network (DNN) inference applications in separate processes, but GPU contention can cause individual inference requests to miss the latency deadlines specified by their service-level objectives (SLOs).

## 为什么值得关注

待编辑增强。

## 摘要原文

Edge GPUs increasingly host concurrent deep neural network (DNN) inference applications in separate processes, but GPU contention can cause individual inference requests to miss the latency deadlines specified by their service-level objectives (SLOs). Temporal scheduling controls when an inference's GPU commands advance, whereas spatial allocation controls the GPU capacity assigned to its command stream. As delaying command release consumes deadline slack while allocating more GPU capacity shortens execution time, meeting per-request SLOs under contention requires jointly coordinating temporal and spatial resources. Yet enforcing SLOs transparently across independent inference processes creates a visibility gap: global coordination requires per-inference boundaries and progress, whereas preserving existing application and inference-backend execution paths leaves the scheduler with only stream-ordered CUDA commands. We present ElasticSched, an SLO-aware scheduler that jointly controls command release and per-stream GPU capacity across processes while leaving those execution paths unchanged. To achieve this, ElasticSched buffers intercepted CUDA commands in per-stream queues to recover inference boundaries and progress, then combines this progress with capacity-latency profiles to estimate remaining time under candidate allocations and compare it with the remaining SLO budget. Evaluation of various workloads on an NVIDIA Jetson Orin shows that ElasticSched improves deadline hit rate by up to 31.9 percentage points over the best-performing temporal-only baseline while preserving best-effort throughput, with 1.5-4.3% inference-latency overhead and CPU consumption of 5.7% for process-local clients and 0.15% for the centralized scheduler.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: slo
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yuhui Li, Jiannong Cao, Ziheng Qin, Zhaorui Zhang, Mingjin Zhang
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
