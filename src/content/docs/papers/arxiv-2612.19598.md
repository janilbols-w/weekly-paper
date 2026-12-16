---
title: "D\\'edale: Exploring Spatiotemporal DVFS for Concurrent Workloads on Power-Limited GPUs"
description: "Power limits often constrain GPU performance."
---

**评分：44/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.19598) · [PDF](https://arxiv.org/pdf/2612.19598)

## 一句话摘要

Power limits often constrain GPU performance.

## 为什么值得关注

待编辑增强。

## 摘要原文

Power limits often constrain GPU performance. Temporal dynamic voltage and frequency scaling (DVFS) adjusts a single shared voltage and clock across all cores over time, so power throttling affects all concurrent kernels. Spatiotemporal DVFS gives groups of cores independent voltages and frequencies, allowing a GPU to devote more power to work that determines completion time. We present D\'edale-Sim, an event-driven simulator for exploring when temporal and spatiotemporal DVFS can save energy or improve performance on a single GPU. Using microbenchmarks and one kernel profile per workload, D\'edale-Sim predicts the power and latency of concurrent kernels. It simulates how each domain's voltage and frequency change over time as the power controller responds to board power, including voltage regulator losses and temperature-dependent leakage. As new operating points take effect, it updates kernel progress and power draw, accounting for clock transition delays and contention in the shared memory system. We validate D\'edale-Sim against measurement on NVIDIA Ampere, Hopper, and Blackwell GPUs. Its mean absolute errors in time and energy are 7.6-11.1% for single kernels, 1.6-3.5% for concurrent kernels, and 2.7-3.0% for multi-GPU training steps. We then use D\'edale-Sim to evaluate spatiotemporal DVFS in three scenarios: distributed training, large language model serving with chunked prefill, and multi-tenant serving. Without slowing critical work, D\'edale-Sim predicts that independent domains save 11.6%, 9.8%, and 17.6% of the energy on average in these scenarios on an A100, and 8.2% on an end-to-end training step. Exploring domain granularity, we find that one domain per graphics processing cluster (GPC), the GPU's existing core cluster, is the sweet spot: seven such domains occupy less than 0.7% of an A100 die, whereas finer domains add area and power for almost no further saving.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distributed training
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Xinting Jiang, Jae-Won Chung, Anhang Li, Ruofan Wu, Junyi Luo, Mosharaf Chowdhury, Dennis Sylvester, Mehdi Saligane
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
