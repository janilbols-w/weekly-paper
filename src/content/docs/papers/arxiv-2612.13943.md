---
title: "Understanding the Effectiveness and Limitations of Resource-Aware Routing in LLM Serving"
description: "The effectiveness of a routing decision in distributed LLM serving depends on the availability of cached context and the inference load at each serving instance."
---

**评分：40/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.13943) · [PDF](https://arxiv.org/pdf/2612.13943)

## 一句话摘要

The effectiveness of a routing decision in distributed LLM serving depends on the availability of cached context and the inference load at each serving instance.

## 为什么值得关注

待编辑增强。

## 摘要原文

The effectiveness of a routing decision in distributed LLM serving depends on the availability of cached context and the inference load at each serving instance. However, external resource pressure can affect inference performance independently of these routing metrics. We develop PressureCache, an experimental framework that integrates external resource pressure with KV-cache locality and inference load. Through four controlled studies comprising 320 runs and 169,908 requests, we characterize routing effectiveness across contention detection, routing response, and latency improvement. We examine these dimensions alongside execution variability using policy-equivalent configurations under homogeneous resource conditions. External CPU pressure changes between 16.7% and 30.0% of routing decisions during contention, but only one of the four primary comparisons satisfies the predefined latency improvement criteria. Independent executions of equivalent routing policies exhibit relative within-seed P95 latency standard deviations of 3.6% for Qwen2.5-7B and 12.5% for Mistral-7B. Our analysis characterizes the relationship between resource measurements, routing behavior, and serving performance, and examines the statistical resolution required to establish dependable latency improvements. These results indicate that evaluating resource-aware routing requires accounting for execution variability in addition to measuring contention, routing response, and latency differences.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Srinivasan Subramanian
- 发布：2026-12-08；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
