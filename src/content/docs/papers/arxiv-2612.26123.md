---
title: "Hybrid Inference: Serving LLMs on Local GPUs with SLO-Aware Remote Offloading"
description: "Demand for large language model (LLM) inference has grown rapidly due to agents, while open-weight models and local hardware have become increasingly capable."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.26123) · [PDF](https://arxiv.org/pdf/2612.26123)

## 一句话摘要

Demand for large language model (LLM) inference has grown rapidly due to agents, while open-weight models and local hardware have become increasingly capable.

## 为什么值得关注

待编辑增强。

## 摘要原文

Demand for large language model (LLM) inference has grown rapidly due to agents, while open-weight models and local hardware have become increasingly capable. Serving LLMs on local hardware is more economical than relying solely on remote providers, but fixed resources become a bottleneck during traffic spikes, leading to long queueing delays and high tail latencies. We formulate this problem as the hybrid inference problem: when and what to offload to minimize cost while not violating latency service-level objectives (SLOs). We show that this problem is NP-hard, and introduce two strawman policies, Eager and Lazy, to address it. We present Nimbus, an SLO-aware router that uses a calibrated timing model to keep local hardware saturated by offloading requests only when they cannot be served locally in time. We evaluate Nimbus on a diverse set of configurations and production traces as well as on live production traffic. Nimbus reduces SLO violations from 50.3% of requests to 0.23% compared to serving all requests locally, and reduces remote cost by 87.3% compared to always offloading. Against Eager, the best strawman policy, Nimbus reduces remote cost by 55.3% and has 5.4x fewer SLO violations. We implemented Nimbus in a production system, reducing SLO violations by 7.5x. Users of the production system now finish end-to-end coding tasks 2.1x faster while offloading only about 2% of requests.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: offloading
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Glen Liu, Muxin Tian, Yiyu Liu, Zhaoyuan Su, Juncheng Yang
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
