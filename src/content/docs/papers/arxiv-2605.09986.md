---
title: "Bit-Budgeted Federated Distillation and Conformal Prediction for Language Models"
description: "A language model learns from text to predict the next word and to answer questions."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2605.09986) · [PDF](https://arxiv.org/pdf/2605.09986)

## 一句话摘要

A language model learns from text to predict the next word and to answer questions.

## 为什么值得关注

待编辑增强。

## 摘要原文

A language model learns from text to predict the next word and to answer questions. Training one usually requires pooling the text, which hospitals and banks often cannot do: privacy rules keep records on site, and remote sites have only slow satellite links. A federated language model avoids pooling: each site learns from its own records and sends short messages to a server that combines them. Such models are in use, but little theory guides two design questions: how far can messages be compressed before the model suffers, and can its answers still carry a reliability guarantee? We bound both. Sites center their word predictions and round them to a few bits after adding a random offset shared with the server. We prove that a bound on the error this adds falls more than fourfold per extra bit, halves when the number of sites doubles, and, at fixed bits per word, does not grow with the vocabulary, so the bits can be chosen from the link capacity before training. For questions, the system returns a short list of candidates containing the correct answer with a chosen probability, such as 90%. Compression keeps this guarantee if the list's cutoff is recalibrated afterward, and we bound the loss otherwise. In experiments with models up to three billion parameters, 8-bit messages cut the 32-bit upload fourfold with no detectable loss in accuracy or reliability, and sites with different model designs train one shared model.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Prasanjit Dubey, Xiaoming Huo
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
