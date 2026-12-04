---
title: "Shifted in Training, Recovered at Inference: Recentering Thinking Models in Privileged On-Policy Self-Distillation"
description: "On-policy self-distillation (OPSD) has recently emerged as a popular post-training method for large language models (LLMs)."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](http://arxiv.org/abs/2612.04920v1) · [PDF](https://arxiv.org/pdf/2612.04920v1)

## 一句话摘要

On-policy self-distillation (OPSD) has recently emerged as a popular post-training method for large language models (LLMs).

## 为什么值得关注

待编辑增强。

## 摘要原文

On-policy self-distillation (OPSD) has recently emerged as a popular post-training method for large language models (LLMs). However, when applied directly to thinking models with long chain-of-thought reasoning, it exhibits several critical issues, particularly performance degradation, reference hallucination, and suppressed reconsideration. We identify an activation offset in the OPSD-trained student whose removal mitigates these issues, and show how to measure it: when the student and its original base model are run on a small set of shared prefixes, each consisting of a held-out question followed by a pre-written answer, their averaged residual streams over a fixed token span differ mainly by one common offset vector per layer that is independent of the question. We propose recentering, a simple training-free correction that subtracts this offset at inference, which effectively reverses the performance degradation and curbs reference hallucination and suppressed reconsideration. In experiments on Qwen3 (1.7B, 4B, 8B) and OLMo 3 (7B), recentering recovered the accuracy lost at the full generation budget and retained 58% to 95% of OPSD's accuracy gain at a short budget. Also, on the Qwen3 models, it reduced reference hallucination by 56% to 75% and restored 35% to 63% of the suppressed reconsideration.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ruijie Wang, Bowen Fan, Tarcisio Mendes de Farias, Ana-Claudia Sima, Michael Krauthammer
- 发布：2026-12-03；更新：2026-12-03
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
