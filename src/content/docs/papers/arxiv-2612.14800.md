---
title: "Multi-Timescale RAN Intelligent Control: Coordinating Network Slicing and Radio Unit Advanced Sleep Modes for Green O-RAN"
description: "Next-generation open radio access network (O-RAN) systems must improve energy efficiency while satisfying the heterogeneous quality-of-service (QoS) requirements of coexisting network slices."
---

**评分：40/100** · AI 基础设施 > 训练与数据中心基础设施 > 能耗、成本与散热

[论文原文](https://arxiv.org/abs/2612.14800) · [PDF](https://arxiv.org/pdf/2612.14800)

## 一句话摘要

Next-generation open radio access network (O-RAN) systems must improve energy efficiency while satisfying the heterogeneous quality-of-service (QoS) requirements of coexisting network slices.

## 为什么值得关注

待编辑增强。

## 摘要原文

Next-generation open radio access network (O-RAN) systems must improve energy efficiency while satisfying the heterogeneous quality-of-service (QoS) requirements of coexisting network slices. In this paper, we formulate a constrained optimization problem that jointly captures slice-aware radio resource scheduling, advanced sleep mode (ASM) decisions, and heterogeneous latency-sensitive traffic, aiming to maximize network-wide energy savings subject to slice-level requirement satisfaction ratio (RSR) constraints. To solve this tightly coupled problem, we propose the multi-timescale joint ASM and network slicing (MT-JAS) framework for multi-cell O-RAN systems. Specifically, a transformer-based multi-head deep reinforcement learning (DRL) agent operates at the larger timescale and determines inter-slice radio resource partitioning and target ASM depth of each radio unit (RU). At the smaller time scale, a buffer-aware finite state machine (FSM) and an earliest deadline first (EDF) scheduler translate these decisions into fine-grained sleep transitions and packet-level resource scheduling. Simulation results show that MT-JAS achieves a better trade-off between energy consumption and slice-level QoS satisfaction than decoupled baselines, with the advantage becoming more pronounced under heavier traffic loads. Furthermore, we implement MT-JAS on an OpenAirInterface (OAI)/FlexRIC-based emulation platform with medium access control (MAC)-layer ASM emulation, demonstrating its practical feasibility with millisecond-level decision latency in a single-cell scenario.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: energy efficiency
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Lingyan Bao, Seong-Lyun Kim, Riku J\"antti, Jemin Lee
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
