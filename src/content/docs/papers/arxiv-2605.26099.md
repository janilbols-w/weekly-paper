---
title: "Do Language Models Need Sleep? Offline Recurrence for Improved Online Inference"
description: "Transformer-based large language models are increasingly used for long-horizon tasks; however, their attention mechanism scales poorly with context length."
---

**评分：43/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2605.26099) · [PDF](https://arxiv.org/pdf/2605.26099)

## 一句话摘要

Transformer-based large language models are increasingly used for long-horizon tasks; however, their attention mechanism scales poorly with context length.

## 为什么值得关注

待编辑增强。

## 摘要原文

Transformer-based large language models are increasingly used for long-horizon tasks; however, their attention mechanism scales poorly with context length. To handle this, we study a sleep-like consolidation mechanism in which a model periodically converts recent context into persistent fast weights before clearing its key-value cache. During the sleep, the model performs N offline recurrent passes over the accumulated context and updates the fast weights in its state-space model (SSM) blocks through a learned local rule. During inference, this shifts extra computation to the sleep while preserving the latency of wake-time prediction. We test our method on controlled synthetic tasks, including cellular automata and multi-hop graph retrieval, as well as a realistic math reasoning task, on which SSM-attention hybrid models fail. We then show that increasing sleep duration N for our models improves performance, with the largest gains on examples that require deeper reasoning. Code available at https://github.com/sangyun884/llm-sleep

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: online inference
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Sangyun Lee, Sean McLeish, Tom Goldstein, Giulia Fanti
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/sangyun884/llm-sleep](https://github.com/sangyun884/llm-sleep)
- 阅读深度：metadata
