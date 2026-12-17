---
title: "CoCo-Alpha: Continual Co-Evolving Long-Horizon Agentic On-Policy Self-Distillation for Alpha Mining"
description: "Alpha mining aims to discover valuable predictive signals from financial markets, yet the high dimensionality, time-varying volatility, heavy-tailed, and low signal-to-noise ratio of markets make it challenging to find profitable alphas that remain effective beyond the period in which they are discovered."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.23219) · [PDF](https://arxiv.org/pdf/2612.23219)

## 一句话摘要

Alpha mining aims to discover valuable predictive signals from financial markets, yet the high dimensionality, time-varying volatility, heavy-tailed, and low signal-to-noise ratio of markets make it challenging to find profitable alphas that remain effective beyond the period in which they are discovered.

## 为什么值得关注

待编辑增强。

## 摘要原文

Alpha mining aims to discover valuable predictive signals from financial markets, yet the high dimensionality, time-varying volatility, heavy-tailed, and low signal-to-noise ratio of markets make it challenging to find profitable alphas that remain effective beyond the period in which they are discovered. Existing LLM-based methods either orchestrate frozen, typically proprietary LLMs in multi-agent frameworks, accumulating experience in external memory rather than in model weights, or train a single agent with reinforcement learning driven solely by sparse trajectory-level rewards, which provide only coarse credit assignment over long-horizon interactions. We propose CoCo-Alpha, a continual co-evolving framework that formulates alpha mining as a long-horizon agentic task with partially observable Markov decision processes and trains a single LLM agent through interaction with the stock markets. CoCo-Alpha lets the agent analyze and summarize its own agent-market interaction histories into genuine structural alpha-skills and, conditioned on these alpha-skills, serve as its own teacher that provides token-level dense supervision through on-policy self-distillation (OPSD). Jointly optimized with group relative policy optimization (GRPO), the policy and the alpha-skill researcher share parameters and thus co-evolve, while the deployed agent requires no alpha-skill researcher, or external memory. On unseen test seeds in the CSI500 market, CoCo-Alpha-4B, trained from Qwen3-4B-Thinking, achieves an annualized excess return (AER) of 0.582 within the evolution window and retains an AER of 0.407 with an information ratio (IR) of 3.657 out of the window, where all single- and multi-agent baselines driven by frontier LLMs such as Kimi-K3 and DeepSeek-V4-Pro suffer negative AER and IR.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Gaochen Wu, Yuehan Jin, Junhui Liu, Dingbin Huang, Hengyu Zhang, Yu Lei, Min Yang
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
