---
title: "SwiftReboot: Fast LLM Inference Engine Restart through Fine-Grained Resource Reuse"
description: "Emerging workflows such as recursive self-improvement are driving increasingly frequent restarts of large language model (LLM) serving engines, making initialization a recurring performance bottleneck."
---

**评分：43/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.16000) · [PDF](https://arxiv.org/pdf/2612.16000)

## 一句话摘要

Emerging workflows such as recursive self-improvement are driving increasingly frequent restarts of large language model (LLM) serving engines, making initialization a recurring performance bottleneck.

## 为什么值得关注

待编辑增强。

## 摘要原文

Emerging workflows such as recursive self-improvement are driving increasingly frequent restarts of large language model (LLM) serving engines, making initialization a recurring performance bottleneck. Existing techniques accelerate initialization or offer reuse confined to specific configurations or resources. At the root of these limitations is an architectural mismatch: resources are tied to the lifetime of the engine, even though reconfiguration affect only a subset of them. We present SwiftReboot, a system for fast and flexible LLM serving engine restarts through fine-grained resource reuse. By virtualizing resource interfaces, SwiftReboot externalizes resource ownership, allowing resources to outlive individual engine processes. SwiftReboot manages resources independently according to their attribute-level dependencies, selectively reusing, repairing, and rebuilding them under reconfiguration. Through layered residency, SwiftReboot preserves data and live execution resources and reuses compilation and tuning results. A pre-initialized standby process further reduces host-side overhead during restart. Integrated with SGLang, SwiftReboot achieves up to 7.1-8.3$\times$ restart speedup, and 6.8-8.3$\times$ sooner first token response under reconfiguration compared with the best baseline, without compromising serving performance and correctness.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: inference engine, llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Rocky Wang, Yuetao Jiang, Bin Liang, Zijie Zhou, Hao Yin, Junping Zhao
- 发布：2026-12-10；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
