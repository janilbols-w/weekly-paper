---
title: "IMPACT: Measuring Conditional Workflow Responses to Single-Span Model Substitution in Stateful LLM Agents"
description: "Selectively replacing individual language-model invocations with smaller models can reduce inference cost in LLM agents."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.11747) · [PDF](https://arxiv.org/pdf/2612.11747)

## 一句话摘要

Selectively replacing individual language-model invocations with smaller models can reduce inference cost in LLM agents.

## 为什么值得关注

待编辑增强。

## 摘要原文

Selectively replacing individual language-model invocations with smaller models can reduce inference cost in LLM agents. Yet an agent call is not an independent request: its output can alter subsequent actions, state transitions, observations, and computation. Local model quality and invocation cost therefore provide only a partial view of a substitution, whose effects may propagate through the rest of the workflow. We present IMPACT, a workload-agnostic intervention methodology for measuring conditional workflow responses to single-span model substitution. Starting from a common restored pre-invocation state, IMPACT uses a four-condition protocol to separate replay fidelity, continuation variation, baseline-model resampling, and candidate substitution. It estimates substitution effects from repeated matched baseline continuations, treating the recorded trajectory as one realization of the baseline workflow. IMPACT characterizes each intervention through local behavior, downstream propagation, final task quality and collateral state outcomes, and resource use, and relates these responses to conditions available before the target invocation. We instantiate IMPACT across six cohorts spanning AppWorld, LoCoMo, and SWE-bench, four agent implementations, and 88,080 live continuations. Across these populations, baseline executions vary, local agreement and final quality often diverge, and resource savings do not consistently align with task outcomes. The resulting conditional response atlas summarizes how substitution effects vary with execution context and population and provides evidence for offloading decisions under explicit quality, risk, and resource objectives. The code is available at: https://github.com/tanylang/AgentSubBench

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: offloading
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Yuncan Zhang, Yilang Tan, Wenshuang Shen, Zongze Yan, Fujun He, Wenqing Chen, Huaxiang Cai, Nianji Zhan, Zibin Zheng
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/tanylang/AgentSubBench](https://github.com/tanylang/AgentSubBench)
- 阅读深度：metadata
