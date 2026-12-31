---
title: "The Model Parking Tax: Configuration-Induced Idle Power in GPU LLM Inference Serving"
description: "LLM inference services keep models resident in GPU memory around the clock to avoid cold starts, and treat the resulting idle power as a fixed cost of readiness."
---

**评分：47/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2605.23918) · [PDF](https://arxiv.org/pdf/2605.23918)

## 一句话摘要

LLM inference services keep models resident in GPU memory around the clock to avoid cold starts, and treat the resulting idle power as a fixed cost of readiness.

## 为什么值得关注

待编辑增强。

## 摘要原文

LLM inference services keep models resident in GPU memory around the clock to avoid cold starts, and treat the resulting idle power as a fixed cost of readiness. Much of it is not fixed. Combining 17 days of production telemetry (599,276 idle samples, 16 H100 GPUs) with controlled experiments on four architectures (H100, A100, L40S, B200), we show that idle power depends not on the resident model but on whether a CUDA context exists: the context forces a DVFS transition that holds the SM clock at full speed at 0% utilization, adding 26-67 W per GPU, while allocated VRAM has no measurable effect ($|\beta| < 0.02$ W/GB). A single driver flag, CUDA_DISABLE_PERF_BOOST, recovers roughly 95-100% of this overhead, with no measured steady-state latency penalty on H100 and A100 (the first request after idle takes 147-220 ms longer) and no throughput penalty in an H100 load test. The overhead scales with the number of contexts: on a 4xH100 node it adds ~52 W per GPU under tensor, data and mixed parallelism. At data-center scale, a mid-range scenario puts the recoverable energy near 460 GWh per year (~180 kt CO2).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 17 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Sai Sathvik Vadari
- 发布：2026-12-01；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
