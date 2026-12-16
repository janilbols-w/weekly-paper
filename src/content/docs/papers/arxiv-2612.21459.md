---
title: "Humor Tax: Post-Training Improves LLM Humor But At What Cost?"
description: "Does post-training impose a measurable \"humor tax\" on language models?"
---

**评分：39/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.21459) · [PDF](https://arxiv.org/pdf/2612.21459)

## 一句话摘要

Does post-training impose a measurable "humor tax" on language models?

## 为什么值得关注

待编辑增强。

## 摘要原文

Does post-training impose a measurable "humor tax" on language models? We start by separating three outcomes often conflated in humor evaluation: failure to produce a usable joke, funniness conditional on a valid attempt, and the repetition of responses elicited by the same prompt. Eleven open checkpoints spanning Tulu 3 and OLMo 3.1 training sequences, a Qwen2.5 base-instruct pair, and a same-base Llama-Tulu comparison generate repeated samples for 100 constrained clean and dark prompts. We use a human study of 2,330 pairwise judgments from 64 raters to compare base and final checkpoints and calibrate an LLM judge. Its prespecified OLMo/Qwen endpoint contrast provides confirmatory evidence; the calibrated LLM tournament maps intermediate stages, while embeddings and structured annotations measure diversity. The confirmatory OLMo/Qwen final-minus-base win-probability difference, combining human votes with deterministic scores for unusable outputs, is +0.262 (95 percent CI [+0.192, +0.331]); the LLM judge favors later checkpoints on five of seven adjacent comparisons among valid attempts. Yet semantic diversity contracts on six of seven transitions, and template reuse often increases. Darker instructions increase content intensity, but we detect no systematic moderation of relative checkpoint effects. Chain-of-thought narrows diversity without improving humor, whereas persona modestly broadens it with model-specific quality effects. The measurable tradeoff is higher conditional quality accompanied by lower within-prompt semantic dispersion and some template convergence.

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

- taxonomy keywords: checkpoint
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Killian Dunne, Jatin Agrawal
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
