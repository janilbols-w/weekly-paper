---
title: "Software-Defined Temporal Super-Resolution of GPU Power Sensing for LLM Inference"
description: "GPUs dominate AI computation, and LLM workloads have become a major source of data centre load."
---

**评分：40/100** · AI 基础设施 > 训练与数据中心基础设施 > 能耗、成本与散热

[论文原文](https://arxiv.org/abs/2612.38030) · [PDF](https://arxiv.org/pdf/2612.38030)

## 一句话摘要

GPUs dominate AI computation, and LLM workloads have become a major source of data centre load.

## 为什么值得关注

待编辑增强。

## 摘要原文

GPUs dominate AI computation, and LLM workloads have become a major source of data centre load. Their power draw fluctuates at millisecond scale both during training and inference. In training, thousands of GPUs synchronously switch between computation and communication, while in inference, requests are batched and alternate between compute-bound prefill and memory-bound decode. At cluster scale, these swings stress power delivery and constrain provisioning. Managing this energy, from per-request attribution to power capping, requires high-frequency power visibility. Yet NVML, the on-board NVIDIA GPU sensor interface, reports windowed averages at intervals of up to one second, missing these dynamics. External instruments measure power rails directly at kilohertz rates, but require per-node installation and are impractical at scale in multi-tenant environments. We present a software-based temporal super-resolution approach that reconstructs high-frequency (up to 20 Hz) GPU power traces at runtime from NVML telemetry and vLLM request logs. A lightweight multilayer perceptron, trained offline against hardware measurements from an external sensor, fuses 1 Hz NVML readings with request-level metadata from the vLLM serving engine. On bursty workloads served by vLLM, it reduces power estimation error by 71% (MAE of 4.05 W vs. 13.79 W for raw NVML) and per-request energy attribution error by 89% (from 14.3% to 1.55%). We further evaluate the utility of super-resolution in a closed-loop use case: a DVFS-based GPU power-capping controller. In replay, the estimates detect 64% of cap violations versus 42% for raw NVML. Our results show that software-based super-resolution supports per-request energy attribution in vLLM serving and helps power management tools to accurately diagnose and take decisions.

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

- taxonomy keywords: power management
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Anastasios Sidiropoulos, Gon\c{c}alo Ferreira, Sangeeth Kochanthara, Bram Veenboer, Shashikant Ilager
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
