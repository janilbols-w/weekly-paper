---
title: "LightSpec: Resilient Speculative Decoding for Scalable LLM Serving via Dynamic Scheduling"
description: "Speculative decoding reduces sequential target-model passes, but a fixed speculative workload can become counterproductive as candidate acceptance and serving load change."
---

**评分：44/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.17465) · [PDF](https://arxiv.org/pdf/2612.17465)

## 一句话摘要

Speculative decoding reduces sequential target-model passes, but a fixed speculative workload can become counterproductive as candidate acceptance and serving load change.

## 为什么值得关注

待编辑增强。

## 摘要原文

Speculative decoding reduces sequential target-model passes, but a fixed speculative workload can become counterproductive as candidate acceptance and serving load change. Existing dynamic methods adapt proposal structure, candidate allocation, or serving execution, yet remain restricted by a shared configuration, a given verification capacity, a particular candidate organization, or a specialized pipeline. We present LightSpec, a training-free framework that formulates dynamic speculative decoding as a closed-loop online scheduling problem, continuously balancing committed progress against the measured costs of drafting and verification. A runtime-aware value model estimates execution time per committed token by combining measured draft and verification costs with an exponential moving average of batch-level committed progress, avoiding unstable per-request acceptance prediction. Based on this model, a budget-then-fill scheduler separately selects the current verification budget and next draft configuration under their asymmetric costs, then uses token-level prefix-survival scores to assign the chosen verification capacity to promising prefix-valid candidates. Observed batch progress continuously updates the value estimate, using measured execution-cost tables. To realize these decisions without serializing the decode pipeline, LightSpec prepares budget-dependent execution shapes one step ahead during draft generation and performs only lightweight GPU-side candidate binding after draft outputs become available. We implement LightSpec in LightLLM with support for integrated MTP modules, autoregressive drafters, and parallel-block drafters. Across diverse models, workloads, proposal mechanisms, and serving conditions, LightSpec improves request throughput by up to 69% over fixed static baselines, 10.3% over a per-setting oracle static baseline, and 16.8% over the dynamic baseline ECHO.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Junyi Chen, Shihao Bai, Zaijun Wang, Xintong Zhao, Chenzhi Hu, Huiyang Xu, Zhou Ting, Hengsheng Lun, Ruihao Gong, Shengzhong Liu, Fan Wu, Guihai Chen
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
