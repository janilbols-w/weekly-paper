---
title: "OverDrive: Fast and Fresh Serving of Vision-Language Driving Programs on Camera Streams"
description: "Vision-language models are becoming the reasoning core of autonomous driving, e.g., in trajectory planning programs."
---

**评分：39/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.13518) · [PDF](https://arxiv.org/pdf/2612.13518)

## 一句话摘要

Vision-language models are becoming the reasoning core of autonomous driving, e.g., in trajectory planning programs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Vision-language models are becoming the reasoning core of autonomous driving, e.g., in trajectory planning programs. However, serving these VLM programs efficiently on a vehicle in real time is challenging. Unlike a traditional batch-oriented model serving scenario, a driving program handles a continuous stream of camera frames, each potentially affecting the vehicle's immediate actions. This adds strict latency requirements and makes frame dropping or batching strategies inadequate. Though there is already work on optimizing specific VLM models, the heterogeneity of different driving programs means hand-written optimizations for one program are not applicable across all. Moreover, optimizing the inference latency of VLM involves many interacting techniques and configurations, making it challenging to find good optimizations without careful analysis and search. Thus we present the OverDrive system. It describes each driving program in a common language and derives from it which work every frame must do. Offline, OverDrive uses this structure to search for a faster implementation that stays faithful to the original. Online, it produces a schedule that keeps the vehicle's trajectory fresh. OverDrive achieves single-frame speedups of 1.5-1.9x on four driving programs, and 1.20x over expert optimization on another. Compared to a standard autotuner, OverDrive finds an optimized program that runs 1.41x faster. It also raises the fraction of time the vehicle holds a fresh enough trajectory from at most 3% to 49-63%.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: model serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jianxin Zhao, Mohammad Khoshkdahan, Jiawen Meng, Lei Wan, Jon Crowcroft, Alexey Vinel
- 发布：2026-12-08；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
