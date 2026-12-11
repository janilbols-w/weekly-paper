---
title: "RFold: Flexible ML Job placement by Co-adapting Job Shape and Cluster Topology"
description: "Allocating resources to distributed machine learning jobs in multi-tenant torus clusters must meet each job's placement and communication requirements, which are typically described using shapes."
---

**评分：40/100** · AI 基础设施 > 服务平台 > 多租户、SLO 与可靠性

[论文原文](http://arxiv.org/abs/2612.16382v1) · [PDF](https://arxiv.org/pdf/2612.16382v1)

## 一句话摘要

Allocating resources to distributed machine learning jobs in multi-tenant torus clusters must meet each job's placement and communication requirements, which are typically described using shapes.

## 为什么值得关注

待编辑增强。

## 摘要原文

Allocating resources to distributed machine learning jobs in multi-tenant torus clusters must meet each job's placement and communication requirements, which are typically described using shapes. There is an inherent tension between minimizing network contention and maximizing cluster utilization: honoring a job's shape leaves accelerators (XPUs) stranded, while scattering the job slows its collective communication. We show that it is possible to achieve both goals simultaneously. Our proposed approach, RFold, adapts both job shapes and the cluster topology at runtime by combining two techniques: (1) folding a job into homomorphic shapes that preserve its communication pattern, and (2) reconfiguring optical circuit switches at a finer granularity than production systems exercise today to support more diverse shapes. A ranking function then selects the placement that needs the least reconfiguration and leaves the least fragmentation for future jobs. On a hardware testbed, folding keeps training iteration time within 3.5% of that under the ideal placement. On a simulated reconfigurable 3D torus of 4096 XPUs, RFold sustains an offered load 2.2- 3.3x higher than that of the baselines under first-in-first-out admission and improves effective utilization by 2-3x over the baselines, even under severe failures.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: multi-tenant
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Shawn Shuoshuo Chen, Eric Ding, Ziyue Qiu, Barry Lyu, Rachee Singh, Minlan Yu, Peter Steenkiste, Srinivasan Seshan
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
