---
title: "ByzPy: A Scalable Multi-Backend Actor System for Byzantine-Robust Learning"
description: "Byzantine machine learning studies how to train accurate models when some workers may behave arbitrarily due to corrupted data, faults, or adversarial control."
---

**评分：41/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.20311) · [PDF](https://arxiv.org/pdf/2612.20311)

## 一句话摘要

Byzantine machine learning studies how to train accurate models when some workers may behave arbitrarily due to corrupted data, faults, or adversarial control.

## 为什么值得关注

待编辑增强。

## 摘要原文

Byzantine machine learning studies how to train accurate models when some workers may behave arbitrarily due to corrupted data, faults, or adversarial control. Despite substantial progress in algorithmic defenses, existing frameworks offer limited support for scalable and heterogeneous execution of Byzantine-resilient algorithms across realistic distributed training environments. We present ByzPy, a multi-backend actor system that unifies robust aggregation, adversarial attacks, and distributed training under a composable programming model. ByzPy introduces decentralized per-node scheduling, a heterogeneous actor pool, and unified communication channels to support parameter-server and peer-to-peer training across CPUs, GPUs, and remote machines. It further enables efficient intra-operator parallelism through chunking and shared-memory tensor exchange. Experiments demonstrate that ByzPy closely reproduces the existing ByzFL framework's operator outputs and end-to-end training behavior across execution backends, while accelerating compute-intensive robust aggregation by up to 17.6x. ByzPy also supports distributed training and executes large-model workloads that exceed the memory capacity of ByzFL's monolithic implementation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distributed training
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jiahe Yan
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
