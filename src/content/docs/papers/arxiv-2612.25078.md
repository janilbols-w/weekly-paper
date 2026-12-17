---
title: "Estimating LLM Serving Latency Near and Beyond the Training Data"
description: "Choosing hardware for serving a large language model (LLM) requires latency estimates for GPUs and models that have not been measured."
---

**评分：40/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.25078) · [PDF](https://arxiv.org/pdf/2612.25078)

## 一句话摘要

Choosing hardware for serving a large language model (LLM) requires latency estimates for GPUs and models that have not been measured.

## 为什么值得关注

待编辑增强。

## 摘要原文

Choosing hardware for serving a large language model (LLM) requires latency estimates for GPUs and models that have not been measured. In this work, we investigate how the error of such estimates changes when the GPU, the model, or the deployment's configuration differs from the training data, and how much one measured run on the target GPU improves them. We predict time per output token (TPOT) with a roofline bound computed from public specifications and with learned corrections to it. We hold out GPUs, GPU families, models, and attention designs from 3,286 runs of the public InferenceX benchmark. We then test the methods blind on five batches of our own measurements on eleven GPUs, released as ServeRoofline-Bench. Near the training data, the learned methods have median TPOT errors of 11.7 to 12.4%, against 68.5% for the bound. On our runs, corrections trained on InferenceX alone overestimate latency on about nine runs in ten. Most InferenceX runs serve large models on four or eight GPUs and stay far below the bound, while most of ours use one or two GPUs and come close to it. Adding 530 of our runs to the InferenceX training data reduces the correction's median error from 63.0% to 11.5% on three GPUs absent from all training data, with models that are in our training runs. Scored on held-out InferenceX runs, the same addition significantly lowers the error at three of the six hold-out levels and raises it by 2.7 points at one. With one short run on the target GPU, rescaling the bound gives a median error below 7% in every blind test on NVIDIA GPUs, and 21.7 to 23.3% on AMD MI350X. On our NVIDIA runs, a correction trained on similar runs has a lower median error than the bound alone in every blind test where it was scored. We also release ServeRoofline, a tool that estimates TPOT before a deployment is measured, with or without one run on the target GPU.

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

- 作者：Yasmin Moslem, John D. Kelleher
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
