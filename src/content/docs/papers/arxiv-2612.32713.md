---
title: "RackRelay: Dynamic, High-Density Multi-LLM Serving on Rack-Scale GPUs"
description: "Inference providers serve large catalogs of LLMs on limited GPUs."
---

**评分：46/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.32713) · [PDF](https://arxiv.org/pdf/2612.32713)

## 一句话摘要

Inference providers serve large catalogs of LLMs on limited GPUs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Inference providers serve large catalogs of LLMs on limited GPUs. Model demand is highly skewed and changes over time, and the combined model footprint often exceeds GPU memory. Providers must therefore share GPUs across models while meeting latency objectives. Time sharing pays for expensive model reloads, and space sharing works only while the co-located models fit in GPU memory. Emerging rack-scale systems have the memory capacity and bandwidth to combine both approaches, which we call time-space sharing. General serving engines like vLLM and SGLang cannot exploit this hardware for time-space sharing because they take tens of seconds to initialize and cannot migrate. We present RackRelay, a multi-LLM serving system that enables efficient time-space sharing on rack-scale GPUs. RackRelay migrates engines in milliseconds and preempts busy ones without losing work, manages model weights across five memory tiers, and dynamically schedules resources across the rack. We also develop a trace-calibrated simulator to evaluate scheduling policies. Experiments show that RackRelay can serve 32 models on eight GPUs with 96.16% joint SLO attainment, compared with 87.77% for the best baseline Prism.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yiming Xiang (University of Texas at Austin), Haiyang Shi (ByteDance Inc), Jiaxin Shan (ByteDance Inc), Emmett Witchel (University of Texas at Austin), Liguang Xie (ByteDance Inc)
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
