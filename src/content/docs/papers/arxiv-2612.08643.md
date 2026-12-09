---
title: "An AI-Native Multi-Agent Resource Provisioning Framework for Right-Sizing Agentic AI Workloads on Kubernetes"
description: "Agentic AI workloads for coding, math, and science are increasingly hosted as long-running pods on GPU-based Kubernetes (K8s) clusters, where a CPU- and DRAM-side harness holds the tools and the loop runtime, driving rounds that alternate tool execution with GPU-side LLM inference."
---

**评分：45/100** · AI 基础设施 > 服务平台 > Gateway、路由与弹性

[论文原文](https://arxiv.org/abs/2612.08643) · [PDF](https://arxiv.org/pdf/2612.08643)

## 一句话摘要

Agentic AI workloads for coding, math, and science are increasingly hosted as long-running pods on GPU-based Kubernetes (K8s) clusters, where a CPU- and DRAM-side harness holds the tools and the loop runtime, driving rounds that alternate tool execution with GPU-side LLM inference.

## 为什么值得关注

待编辑增强。

## 摘要原文

Agentic AI workloads for coding, math, and science are increasingly hosted as long-running pods on GPU-based Kubernetes (K8s) clusters, where a CPU- and DRAM-side harness holds the tools and the loop runtime, driving rounds that alternate tool execution with GPU-side LLM inference. Each job's footprint fluctuates between CPU-heavy tool phases and GPU-heavy LLM inference, and varies across prompts and runs. Because new tasks have no exact usage history to size from, users declare heavily inflated compute resource needs to be safe. The resulting over-provisioning wastes cluster energy and, under heavy cluster load, strands schedulable pods in the pending queue, lowering job completion throughput. We present KAIROS, a four-agent K8s plugin compatible with llm-d that addresses over-provisioning through vertical autoscaling: it right-sizes harness pods at creation before scheduling, predicts resource demand by reading the workload's source code, refines the estimates with live monitoring, and steers with LLM-driven agentic event graph search. Real-world experiments on a GPU cluster show that, against the best baseline on each metric, KAIROS saves 24.3% of total cluster energy at low load and 9.5% at high load, while improving job completion throughput by 1.16x and 2.19x. In a throughput-priority mode that keeps worker nodes in service instead of moving them to low-power states, KAIROS lifts job completion throughput to 2.58x while spending 24.5% more energy than the best baseline.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: autoscaling
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jinghua Wang, Asser Tantawi, Vishakha Ramani, Srinivasan Parthasarathy, Alaa S. Youssef, Chen Wang, Yue Zhu, Fabio Oliveira, Tamar Eilam, Jiaxi Li, Klara Nahrstedt, Deming Chen
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
