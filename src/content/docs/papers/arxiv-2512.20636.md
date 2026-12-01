---
title: "GatePrune: Data-free Pruning of Self-attention Layers via Query-Key Coupling"
description: "Although the Self-Attention mechanism is a primary contributor to the inference latency of large language models (LLMs), many Self-Attention layers can be removed with little loss in accuracy."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2512.20636) · [PDF](https://arxiv.org/pdf/2512.20636)

## 一句话摘要

Although the Self-Attention mechanism is a primary contributor to the inference latency of large language models (LLMs), many Self-Attention layers can be removed with little loss in accuracy.

## 为什么值得关注

待编辑增强。

## 摘要原文

Although the Self-Attention mechanism is a primary contributor to the inference latency of large language models (LLMs), many Self-Attention layers can be removed with little loss in accuracy. We attribute this to the Attention Suppression Hypothesis: during pre-training, deeper Self-Attention layers learn to suppress their outputs, making them redundant. Leveraging this insight, we propose GatePrune, a one-shot, data-free method that scores and removes redundant Self-Attention layers from pre-trained weights alone-with zero calibration data, zero forward passes, and no fine-tuning. Free of the calibration-set dependence of data-driven methods, GatePrune can prune a 13B-parameter model in 30s only on a CPU when the model does not fit in GPU memory. It removes up to 40% of the Self-Attention layers at a cost of at most 1.5 percentage points in average zero-shot accuracy, while speeding up inference by $1.30\times$ and accelerating pruning by $\mathbf{1000\times}$.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Dhananjay Saikumar, Blesson Varghese
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
