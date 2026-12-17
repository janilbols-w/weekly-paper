---
title: "Activation-Steered Personas in Task-Oriented LLM Agent Simulations"
description: "Large language models are increasingly used to simulate user and system behavior in task-oriented dialogue (TOD), yet personality control remains largely prompt-based, making trait expression hard to regulate across turns."
---

**评分：38/100** · AI 基础设施 > 服务平台 > 可观测性与 Benchmark

[论文原文](https://arxiv.org/abs/2612.25072) · [PDF](https://arxiv.org/pdf/2612.25072)

## 一句话摘要

Large language models are increasingly used to simulate user and system behavior in task-oriented dialogue (TOD), yet personality control remains largely prompt-based, making trait expression hard to regulate across turns.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models are increasingly used to simulate user and system behavior in task-oriented dialogue (TOD), yet personality control remains largely prompt-based, making trait expression hard to regulate across turns. We investigate activation steering as an inference-time mechanism for inducing and adapting personality in TOD simulation. User-side steering (US) applies fixed Big Five trait-pole vectors with scalar coefficients to generate users of varying trait intensity, while system-side adaptive steering (SA) predicts per-turn coefficients from context to adapt the system agent. We evaluate four conditions (Baseline, SA, US, US+SA) on the Schema-Guided Dialogue benchmark across Restaurants and Movies, using Qwen2.5-7B-Instruct as the primary model and Llama-3.1-8B-Instruct for robustness. Activation-level personality control affects TOD behavior, but its benefits depend on domain, trait observability, and steering strength. SA improves task metrics slightly, with larger gains in pairwise-judged user satisfaction and truthfulness, mainly in Restaurants, where dialogues contain richer personality-relevant slots. User-side steering produces observable expression only for affectively expressive traits (careless, outgoing, compassionate, nervous) at stronger steering, while consistent and solitary remain hard to observe. Adding SA to steered users yields modest task-level changes but significantly improves judged truthfulness (+8.3 pp) and user satisfaction (+2.7 pp). Composition analysis shows SA does not mirror the user's trait but defaults to a Conscientiousness-centered strategy, adapting socially only when trait expression is strong. Overall, activation steering is a viable alternative to prompt-based personality conditioning for TOD simulation, provided its effects are evaluated with respect to trait observability, steering strength, and task-domain personality relevance.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: observability
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Maryam Shoaeinaeini, Bernardo Rodrigues, Adib Mosharrof, A. B. Siddique, Brent Harrison
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
