---
title: "FleetRSI: Scaling Recursive Self-Improvement for LLM Serving via Agent-GPU Disaggregation"
description: "Recursive self-improvement (RSI) enables LLM agents to automatically optimize LLM serving engines across kernels, schedulers, and parallel topologies, unlocking substantial throughput and latency gains."
---

**评分：50/100** · AI 基础设施 > 集群与资源系统 > 资源解耦

[论文原文](http://arxiv.org/abs/2612.16214v1) · [PDF](https://arxiv.org/pdf/2612.16214v1)

## 一句话摘要

Recursive self-improvement (RSI) enables LLM agents to automatically optimize LLM serving engines across kernels, schedulers, and parallel topologies, unlocking substantial throughput and latency gains.

## 为什么值得关注

待编辑增强。

## 摘要原文

Recursive self-improvement (RSI) enables LLM agents to automatically optimize LLM serving engines across kernels, schedulers, and parallel topologies, unlocking substantial throughput and latency gains. However, existing RSI frameworks fail to scale this optimization: serial loops advance one round at a time, statically bound parallel agents leave GPUs idle during LLM decision bubbles, and stateless accelerator pools trigger frequent engine restarts across heterogeneous serving configurations. Consequently, tuning a single deployment stretches into multi-day cycles with severely underutilized GPUs, failing to keep pace with rapid model and workload releases. We present FleetRSI, the first disaggregated RSI system that separates agent exploration from GPU execution to achieve two-sided scaling across both agent concurrency and GPU capacity. To scale orthogonal exploration without centralized dispatch bottlenecks, FleetRSI decouples trunk-level macro planning from snapshot-pinned local optimization, steering concurrent agents along distinct directions without disruptive mid-flight resynchronization. To overcome serial trunk verification, FleetRSI speculatively validates queued candidates along a gain-ranked, load-adaptive prefix chain, accelerating verified, monotonic trunk evolution without stalling the GPU pool. To prevent frequent engine restarts across mixed requests, FleetRSI models GPU groups as stateful entities -- bare GPUs or resident engines -- with affinity batching, maximizing warm engine reuse as cluster capacity scales. Evaluated on production LLM serving workloads scaling up to 128 agents and 64 GPUs, FleetRSI sustains up to 86% GPU pool occupancy, scales verified evaluation throughput by up to 55x, and reaches target serving throughput 1.58x faster than statically bound multi-agent RSI while outperforming stock SGLang by 35.9% within one hour.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu disaggregation
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yifei Liu, Junbin Pan, Juntong Wu, Junyi Chen, Haiyuan Zhao, Xiaoxu Chen, Weihang Chen
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
