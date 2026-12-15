---
title: "Pretraining Loss Landscape Predicts Downstream Task Performance of Instruction-tuned and Quantized Large Language Models"
description: "Scaling laws reliably predict pretraining loss of large language models (LLMs)."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.18699) · [PDF](https://arxiv.org/pdf/2612.18699)

## 一句话摘要

Scaling laws reliably predict pretraining loss of large language models (LLMs).

## 为什么值得关注

待编辑增强。

## 摘要原文

Scaling laws reliably predict pretraining loss of large language models (LLMs). But before deployment, they are often subject to post-training alignment and quantization, which is known to introduce substantial drifts in parameter space, leading to high variability in downstream task performances uncorrelated with the drifted pretraining loss. This makes the outcome of model quantization after post-training alignment highly unpredictable in practice, regressing from predictable scaling back to repetitive trial-and-error. Here we ask whether measurements of pretraining loss contained extra information about how well instruction-tuned and quantized LLMs would perform in downstream tasks. By means of a systematic empirical study, we show that, though the pretraining loss value itself does not explain downstream task performances, the local loss landscape, to a notably high degree, does. Our findings suggest the existence of implicit, yet easy-to-measure, higher-order pretraining loss landscape features that predict downstream task performance of post-training optimized and quantized LLMs within a model family.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Gennaro Gala, Johannes C. Thiele, Xin Wang
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
