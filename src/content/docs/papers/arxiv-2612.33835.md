---
title: "CRED: Contrastive Residual Embedding Decoding for Selective Concept Suppression in Large Language Models"
description: "Large language models (LLMs) trained on web-scale data inevitably retain outdated, private, or undesired knowledge, raising concerns for privacy, safety, and reliability."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.33835) · [PDF](https://arxiv.org/pdf/2612.33835)

## 一句话摘要

Large language models (LLMs) trained on web-scale data inevitably retain outdated, private, or undesired knowledge, raising concerns for privacy, safety, and reliability.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) trained on web-scale data inevitably retain outdated, private, or undesired knowledge, raising concerns for privacy, safety, and reliability. Existing unlearning methods rely on retraining or finetuning, which is costly and risks catastrophic forgetting. We propose Contrastive Residual Embedding Decoding (CRED), an inference-time framework for API-level suppression of restricted knowledge that requires no modification to the target LLM's parameters. Given a query, CRED builds retrieval-augmented prompts from retain and suppression knowledge graphs, measures how far the original hidden state extends from the retain-conditioned state toward the suppress-conditioned state in multiple decoder layers, counteracts only that positive component, and fuses the corrected layers for decoding. On TOFU and MUSE-News, CRED lowers forget-set ROUGE to or below that of a model retrained without the restricted data, and prompting with the same retrieved evidence does not reproduce this suppression. Under a quantization deviation metric, CRED is robust to 8/4-bit inference. Among the evaluated inference-time baselines, CRED attains the PrivLeak closest to the retrained reference on MUSE-News.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Kai-Lin Yang, Kumail Alhamoud, Angela Li, Yung-Hui Li, Wen-Huang Cheng, Hong-Han Shuai
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
