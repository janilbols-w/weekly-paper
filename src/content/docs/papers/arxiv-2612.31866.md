---
title: "Reading the Plan: Multi-Horizon Future-Action Prediction from Frozen Hidden States in LLM Agents"
description: "Tool-using LLM agents operate sequentially: they reason, call a tool, observe its result, and repeat."
---

**评分：39/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.31866) · [PDF](https://arxiv.org/pdf/2612.31866)

## 一句话摘要

Tool-using LLM agents operate sequentially: they reason, call a tool, observe its result, and repeat.

## 为什么值得关注

待编辑增强。

## 摘要原文

Tool-using LLM agents operate sequentially: they reason, call a tool, observe its result, and repeat. Each call blocks on execution, leaving the accelerator idle with no cheap signal about what comes next. We show that signal already exists: future tool calls are linearly decodable from a single frozen residual-stream state at roughly three-quarters model depth, a byproduct of the forward pass that commits to the current action. A 1.01M-parameter MLP reading this state predicts the tool call ($k=1,3,5$ steps ahead) at 0.09 ms per decision, requiring neither fine-tuning nor a second model copy. Across three architectures spanning a 3.4x parameter range, $k=1$ accuracy varies by under two points. Against a matched one-hot-only classifier, the hidden state adds 20 to 35 points at $k=1$, widening with horizon, ruling out current-action identity as the source. On a 110-tool benchmark, the probe matches full-corpus Markov counts overall at one step ($k=1$) but nearly doubles their accuracy on hard, low-confidence examples (0.562 versus 0.306) and surpasses them under confidence gating. It also outperforms the model's verbalized predictions by 12--30 points even under the three-shot chain-of-thought, showing that future behavior is encoded in activations but poorly accessible through self-report. On smaller vocabularies, the probe matches or beats QLoRA at a fraction of the cost. A meaningful share of an agent's future behavior is already sitting in its activations, cheaply readable for prefetching, scheduling, and monitoring.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Laksh Advani, Suraj Maharjan, Isha Chaturvedi
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
