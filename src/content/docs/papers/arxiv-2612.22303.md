---
title: "MIND: A Naturalistic Corpus of Longitudinal Dialogues for Mental State Inference about Non-Ideal Agents"
description: "As interactions between humans and large language models (LLMs) expand into domains like mental health support, accurately modeling human minds becomes essential."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.22303) · [PDF](https://arxiv.org/pdf/2612.22303)

## 一句话摘要

As interactions between humans and large language models (LLMs) expand into domains like mental health support, accurately modeling human minds becomes essential.

## 为什么值得关注

待编辑增强。

## 摘要原文

As interactions between humans and large language models (LLMs) expand into domains like mental health support, accurately modeling human minds becomes essential. However, existing LLM benchmarks reward consistent and normative answers. Optimizing for these pulls models' assumptions toward rational choice theory. Real people are non-ideal agents, especially in hot states such as a psychological crisis: what they say about their own minds is shaped by self-presentation and often revised later. We introduce MIND (Mental-state Inference in Naturalistic Dialogues), a framework and corpus derived from longitudinal mental health support dialogues, designed to assess empathic accuracy in applied theory of mind (ToM). MIND scores a model's inferences about a client's thoughts, wants and feelings against the client's own later account. Across 24 LLMs from five families, the best model correctly answers 62% of items. While newer models are significantly better at utilizing context that supports the answer, they remain almost equally vulnerable to being misled by refuting evidence, calling for model training and evaluation that reward epistemic vigilance. Self-distillation on MIND raises a 9B model's accuracy from 44% to 70% and its vigilance above every model evaluated, without hurting the quality of its responses.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ziyi Zhu, Thomas D. Hull, Caitlin A. Stamatis, Saki Shinoda, Daniel R. Cahn
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
