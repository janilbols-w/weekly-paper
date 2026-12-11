---
title: "Enabling Performant and Flexible Model-Internal Observability for LLM Inference"
description: "Inference-time workloads increasingly need a model's internal states, not just its outputs."
---

**评分：49/100** · AI 基础设施 > 服务平台 > 可观测性与 Benchmark

[论文原文](https://arxiv.org/abs/2605.11093) · [PDF](https://arxiv.org/pdf/2605.11093)

## 一句话摘要

Inference-time workloads increasingly need a model's internal states, not just its outputs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Inference-time workloads increasingly need a model's internal states, not just its outputs. Today's tools force a tradeoff: framework hooks can expose a broad range of tensors but without a data path to preserve serving performance, while engine-bound APIs return only what the engine chooses to expose. We present DMI-Lib, a deep model inspection system that collects, analyzes, and stores a broad range of model-internal data. DMI-Lib pulls data off the inference hot path with $Ring^2$, a GPU--CPU memory abstraction that stages captured tensors apart from serving buffers, then drains them through a pipelined path that yields to serving traffic under PCIe contention. Users select observation sites via a configurator, portable across inference backends, without touching the engine or losing its optimizations. Across 4--14B models, DMI-Lib captures up to 280 hook points with 3.6\% average overhead in offline batch inference and under 3\% average overhead to per-token latency exporting all per-layer hidden states at up to 64 requests/s online serving, 2--15$\times$ less than baselines with comparable observability. DMI-Lib delivers internal states to online monitors within milliseconds and speeds up distillation data collection by 2.88$\times$ over Hugging Face. DMI-Lib is open-sourced at https://github.com/ProjectDMX/DMI.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: observability
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Nengneng Yu, Sixian Xiong, Yibo Zhao, Wei Wang, Zaoxing Liu
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/ProjectDMX/DMI](https://github.com/ProjectDMX/DMI)
- 阅读深度：metadata
