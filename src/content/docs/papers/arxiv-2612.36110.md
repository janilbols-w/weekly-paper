---
title: "Agentic Optimization for Hardware-Aware Large Language Model Compression"
description: "Large language model (LLM) compression policies can combine weight quantization, low-rank key-value (KV) representations, and sparse attention."
---

**评分：44/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.36110) · [PDF](https://arxiv.org/pdf/2612.36110)

## 一句话摘要

Large language model (LLM) compression policies can combine weight quantization, low-rank key-value (KV) representations, and sparse attention.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model (LLM) compression policies can combine weight quantization, low-rank key-value (KV) representations, and sparse attention. These choices affect both model quality and inference efficiency, with trade-offs that vary across models, workloads, and deployment objectives. We present Agentic Compression Optimizer (ACO) for joint weight and attention compression. ACO uses LLM guidance to decide where to search next based on measured feedback, then deterministically selects a compression policy that satisfies the compatibility constraints. Because the planner chooses directions rather than configuration values, its actions do not grow with the search space. To support different compression methods and workloads, we encode their available settings, compatibility constraints, and evaluation backends in a shared registry. As a case study, we combine weight quantization and low-rank KV compression with BLASST sparse attention. We evaluate ACO against exhaustively measured oracles for Qwen3-8B, Llama-3-8B, and GPT-OSS-20B at 8K and 32K, charging every method only for distinct policy evaluations. In the primary Qwen3-8B study, ACO recovers all four Pareto-optimal policies in every run, using 19% of the GPU time needed to measure the full domain. Across five model and context settings, it finds more feasible and near-optimal policies than multi-objective Bayesian optimization (MOTPE) and LLM optimization by prompting (OPRO). Evaluating four policies per LLM call reduces planner calls and tokens by 75% without reducing recovery. For GPT-OSS-20B at 32K, the selected policy reduces prefill latency by 29.9% while satisfying the held-out accuracy constraint.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: hardware-aware
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yingbing Huang, Tharun Adithya Srikrishnan, Steven K. Reinhardt, Deming Chen
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
