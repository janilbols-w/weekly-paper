---
title: "Demystifying the Microarchitectural Bottlenecks of Agentic Coding Workloads using Sisyphus: Characterization, Analysis, and Implications for Future CPUs"
description: "In agentic coding workloads, execution alternates between a large language model (LLM) provider, which serves each LLM call, and a general-purpose CPU, which executes the harness (i.e., the software around the LLM) and its tools."
---

**评分：48/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.31724) · [PDF](https://arxiv.org/pdf/2612.31724)

## 一句话摘要

In agentic coding workloads, execution alternates between a large language model (LLM) provider, which serves each LLM call, and a general-purpose CPU, which executes the harness (i.e., the software around the LLM) and its tools.

## 为什么值得关注

待编辑增强。

## 摘要原文

In agentic coding workloads, execution alternates between a large language model (LLM) provider, which serves each LLM call, and a general-purpose CPU, which executes the harness (i.e., the software around the LLM) and its tools. Unlike in conventional LLM serving, the CPU thus lies on the critical path and becomes a bottleneck as LLM serving gets faster: across four real LLM providers, the median CPU share of the end-to-end latency increases from 13.1-26.2% at the slowest provider to 50.3-67.3% at the fastest. Yet, their microarchitectural bottlenecks on high-performance CPUs are underexplored. Our goal is to identify these bottlenecks and how they differ from those of traditional CPU benchmarks (e.g., SPEC CPU, DCPerf). Profiling them is hard: their execution is nondeterministic, and no existing method separates the CPU work of the harness from that of its tools. We develop Sisyphus, which replays these workloads and measures the CPU work of the harness and the tools separately. We rigorously validate that Sisyphus provides reproducible and repeatable executions across many tasks, LLMs, and harnesses. Using Sisyphus, we characterize 36 tasks, two harnesses, two LLMs, and two high-performance CPUs (x86 and ARM), yielding 19 key observations and five implications. Unlike in traditional benchmarks, the single-thread frontend, especially branch prediction, is a key bottleneck: these workloads mispredict branches 2.8-4.2x more often than server workloads, whereas neither halving the cores nor SMT changes their median end-to-end latency by more than 0.3%. Future CPUs should thus strengthen the single-thread frontend, starting with branch prediction, and treat the harness as a first-order design target. Sisyphus is open-source: https://github.com/Huawei-FroSA/Sisyphus

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 10 |
| reproducibility | 8 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Jeferson Morales Mariciano, Tianrui Hu, Giulio Ferraro, Alesio Demiri, Jianming Cheng, Cheng Zhang, Bingyang Liu, Konstantinos Kanellopoulos, Onur Mutlu, Javier Picorel, Rahul Bera
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/Huawei-FroSA/Sisyphus](https://github.com/Huawei-FroSA/Sisyphus)
- 阅读深度：metadata
