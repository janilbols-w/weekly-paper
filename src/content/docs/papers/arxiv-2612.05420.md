---
title: "Toward an Adaptive Optimizer for Generative Inference with Large Language Models"
description: "LLM inference systems expose a growing set of optimizations for memory, compute, scheduling, and execution, making it increasingly difficult to hand-tune the systems for evolving generative workloads."
---

**评分：38/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](http://arxiv.org/abs/2612.05420v1) · [PDF](https://arxiv.org/pdf/2612.05420v1)

## 一句话摘要

LLM inference systems expose a growing set of optimizations for memory, compute, scheduling, and execution, making it increasingly difficult to hand-tune the systems for evolving generative workloads.

## 为什么值得关注

待编辑增强。

## 摘要原文

LLM inference systems expose a growing set of optimizations for memory, compute, scheduling, and execution, making it increasingly difficult to hand-tune the systems for evolving generative workloads. We argue for introducing a logical--physical separation for generative execution. Our vision is to represent inference through logical state, operators, and constraints, and to map admissible logical plans to cost-optimized physical realizations. Because inference state and resource conditions evolve during generation, planning must be state-dependent and adaptive, with support for both physical and logical replanning. This abstraction aims to provide a common foundation for composing existing LLM serving optimizations and for building more autonomous and cost-aware inference systems.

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

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ruben Mayer, Nikita Agrawal, Alisa Pogodaeva
- 发布：2026-12-03；更新：2026-12-03
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
