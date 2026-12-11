---
title: "TimelyRT: Compiling LLM Serving Engines with Explicit Time"
description: "Large language model (LLM) serving performance depends jointly on model architecture, inference method, and hardware."
---

**评分：45/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.14413) · [PDF](https://arxiv.org/pdf/2612.14413)

## 一句话摘要

Large language model (LLM) serving performance depends jointly on model architecture, inference method, and hardware.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model (LLM) serving performance depends jointly on model architecture, inference method, and hardware. General-purpose frameworks split a host scheduler from a model runner behind a fixed boundary, adding cross-layer porting effort, hybrid-state waste, and GPU resource conflicts. Stateless graph compilers and kernel languages optimize only within single steps or individual kernels, leaving state lifecycles and cross-stream timing in handwritten host code. We present TimelyRT, a compiler for programming bespoke LLM serving engines from modular model, method, and hardware specifications. Above individual operators, the Timely language pairs single-request math and per-axis state formats with explicit logical time ($t$), checked statically for well-formedness across readiness, slice safety, and deadlock freedom. Over a unified intermediate representation (TimelyRT IR), TimelyRT removes the scheduler-runner split by co-generating a single-table host runtime and fused kernels. From $t$ and hardware rules, the compiler derives buffer lifetimes and stream events while co-optimizing memory, compute partitions, and batch schedules. Across dense, mixture-of-experts (MoE), and hybrid models, TimelyRT compiles engines from 113-150 lines of Timely in 13-23 s (23-55x less porting code), achieving up to 1.85x higher throughput and 7.6x lower p95 latency than vLLM and SGLang.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Zhuohang Bian, Xuxiao Yang, Zhuoran Li, Ruiyang Ma, Teng Ma, Zhe Zhou, Youwei Zhuo
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
