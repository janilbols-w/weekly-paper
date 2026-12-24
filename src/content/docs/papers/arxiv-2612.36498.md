---
title: "SAGER: Fine-Grained and Dynamic GPU Scheduling for SLM-Agent Serving"
description: "Small Language Model (SLM) agents execute complex tasks through sequences of language-model invocations whose computational requirements evolve throughout execution."
---

**评分：47/100** · AI 基础设施 > 集群与资源系统 > GPU 调度与虚拟化

[论文原文](https://arxiv.org/abs/2612.36498) · [PDF](https://arxiv.org/pdf/2612.36498)

## 一句话摘要

Small Language Model (SLM) agents execute complex tasks through sequences of language-model invocations whose computational requirements evolve throughout execution.

## 为什么值得关注

待编辑增强。

## 摘要原文

Small Language Model (SLM) agents execute complex tasks through sequences of language-model invocations whose computational requirements evolve throughout execution. As agent sessions progress from lightweight planning to long-context reasoning, GPU demand shifts accordingly, making static resource allocation increasingly inefficient. Existing serving systems are unable to respond to these runtime changes, resulting in resource imbalance, excessive waiting time, and degraded responsiveness. In this paper, we present SAGER, a fine-grained GPU resource scheduling framework that coordinates request scheduling and GPU resource provisioning for shared-GPU SLM-agent serving. By jointly determining invocation placement and GPU partition allocation, SAGER continuously aligns serving capacity with changing workload demand, reducing resource contention and improving responsiveness. We implement SAGER on Kubernetes using NVIDIA Multi-Instance GPU and evaluate it with state-of-the-art SLMs and agent workloads. SAGER achieves up to 44.9x lower per-invocation latency while consistently meeting latency objectives under dynamic workloads, outperforming static and coarse-grained baselines.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu scheduling
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Hyejung Hwang, Jaeyoung Sim, Yuhsing Li, Ganghyun Kim, Chaerim Lim, Rathijit Sen, Jinkyu Jeong, Sangming Jung, Dongwook Kim, Takki Yu, Kwanghyun Park
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
