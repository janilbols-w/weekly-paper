---
title: "White-Box Model Serving at Scale"
description: "Language models are powerful yet opaque."
---

**评分：43/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.21589) · [PDF](https://arxiv.org/pdf/2612.21589)

## 一句话摘要

Language models are powerful yet opaque.

## 为什么值得关注

待编辑增强。

## 摘要原文

Language models are powerful yet opaque. White-box methods for interpretability, safety monitoring, and activation steering open this black box by inspecting and modifying internal activations during inference. These methods need to scale to frontier models with hundreds of billions of parameters. However, production serving engines such as vLLM and SGLang struggle to support such white-box methods because they assume that no client observes or alters the forward pass. White-box interventions instead break this assumption by requiring per-request control flow and accessible internal tensors, forcing existing tools either to freeze predefined operations at startup or to fall back to global eager execution. We present NNceptor, a white-box model serving system that runs dynamic, per-request Python interventions while preserving the scalability and performance of production serving. To achieve this, NNceptor combines two core techniques: execution virtualization runs each request's program as a coroutine over its own batch rows, coalescing calls across requests and hiding GPU sharding; and on-demand state materialization reconstructs only queried internal slices from compact boundary states that kernels already write while splitting CUDA graphs only at declared hook taps, keeping fused kernels and compiled graph spans intact. Plugged into unmodified vLLM across models up to 405B parameters, NNceptor retains 87-98% of native throughput for live Python interventions at compiled tap sites and 34-78% in eager mode at undeclared sites, delivering up to 9.2x higher offline throughput and >9x higher sustainable online load over existing dynamic serving systems.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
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

- 作者：Zikai Wang, Jaden Fiotto-Kaufman, Adam Belfki, Emma Bortz, Cheng Tan, David Bau
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
