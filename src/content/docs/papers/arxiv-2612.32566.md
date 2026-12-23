---
title: "Weight-Space Model Pruning"
description: "Pre-trained models increasingly have to run on devices with far less memory, compute and energy than went into training them, and pruning, which removes parts of a trained model, is the usual way to make them fit."
---

**评分：47/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.32566) · [PDF](https://arxiv.org/pdf/2612.32566)

## 一句话摘要

Pre-trained models increasingly have to run on devices with far less memory, compute and energy than went into training them, and pruning, which removes parts of a trained model, is the usual way to make them fit.

## 为什么值得关注

待编辑增强。

## 摘要原文

Pre-trained models increasingly have to run on devices with far less memory, compute and energy than went into training them, and pruning, which removes parts of a trained model, is the usual way to make them fit. Without retraining, the two common approaches each involve a trade-off. Unstructured pruning zeroes individual weights and preserves accuracy at moderate sparsity, but the weight matrices stay the same size, so ordinary hardware still multiplies every zero and the model runs no faster. Structured pruning removes whole channels, heads or ranks and does make the matrices smaller, but training-free methods apply the same cut at the same ratio to every layer and lose accuracy once they remove more than one percent of the parameters. In this paper, we introduce weight-space pruning, which treats each layer as its own problem. An LLM agent reads the model's code, weights and activations, decides which layers to change and how, and writes a closed-form edit for each one, such as a low-rank factorization, the removal of channels that almost never fire, or a least-squares refit of the remaining weights, all without gradients or retraining. We evaluated this approach on speech, vision and language models with six different LLM agents from two providers. Each agent could check its edits on a small development set only a limited number of times, so it could not tune against that set, and every pruned model was then evaluated on a sealed test set that no agent had seen. Across these experiments and across the different agents, weight-space pruning outperformed the traditional approaches, saving compute where they either saved none or failed, and the pattern held across all three modalities.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning, sparsity
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Shreyas Fadnavis, Anirudh Rayas, Praitayini Kanakaraj, Felix Wyss
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
