---
title: "EdgeVisor: Breaking the Optimization Deadlock in Collaborative LLM Inference across Mobile Devices"
description: "Deploying Large Language Models (LLMs) in edge-native environments is fundamentally bottlenecked by dual Zero-Prior dynamics: transient hardware capabilities and stochastic wireless connectivity."
---

**评分：40/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.08632) · [PDF](https://arxiv.org/pdf/2612.08632)

## 一句话摘要

Deploying Large Language Models (LLMs) in edge-native environments is fundamentally bottlenecked by dual Zero-Prior dynamics: transient hardware capabilities and stochastic wireless connectivity.

## 为什么值得关注

待编辑增强。

## 摘要原文

Deploying Large Language Models (LLMs) in edge-native environments is fundamentally bottlenecked by dual Zero-Prior dynamics: transient hardware capabilities and stochastic wireless connectivity. Consequently, existing distributed inference systems are trapped in an Optimization Deadlock: rigid static partitioning inevitably yields computational stragglers, while naive dynamic offloading triggers prohibitive migration storms due to the gigabyte-scale, state-heavy KV-Cache. To break this deadlock, we architect EdgeVisor, a high-performance distributed inference runtime built upon a capability-centric virtualization kernel. EdgeVisor introduces the Virtual Group (VG) abstraction to function as an architectural shock absorber, decoupling the logical execution pipeline from underlying physical volatility. Internally, a three-granularity Just-In-Time (JIT) orchestrator dynamically recompiles execution plans across Task, Token, and Layer levels. Crucially, EdgeVisor pairs this global planner with an indirection-based execution fabric and a Shadow KV-Cache manager, transforming destructive topology reconstruction into lightweight, zero-downtime pointer swizzling. Experiments on a heterogeneous mobile cluster demonstrate that EdgeVisor improves overall inference throughput by 1.65$\times$ and reduces tail latency by 46\% to 60\% compared to state-of-the-art baselines, paving the way for robust, privacy-preserving AI capabilities on unpredictable edge infrastructures.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yanhui Bian, Weihong Wu, Can Chen, Jiayi He, Caiqi Zhou, Zonghang Li, Yingsheng Geng, Hongfang Yu, Hongke Zhang
- 发布：2026-12-05；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
