---
title: "LoopIn: Closed-Loop Latent Reasoning with Frozen Large Language Models"
description: "Latent reasoning lowers chain-of-thought (CoT) token cost in large language models (LLMs) by moving intermediate steps into continuous vectors."
---

**评分：42/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.42720) · [PDF](https://arxiv.org/pdf/2612.42720)

## 一句话摘要

Latent reasoning lowers chain-of-thought (CoT) token cost in large language models (LLMs) by moving intermediate steps into continuous vectors.

## 为什么值得关注

待编辑增强。

## 摘要原文

Latent reasoning lowers chain-of-thought (CoT) token cost in large language models (LLMs) by moving intermediate steps into continuous vectors. Despite recent progress, existing methods face a dilemma: in-model methods modify LLM weights, whereas open-loop modular methods keep the LLM frozen by leaving it silent until decoding. To address this dilemma, we shift modular latent reasoning from one-way drafting to closed-loop interaction and introduce LoopIn, which pairs a frozen LLM with a lightweight external reasoner. Specifically, the frozen LLM encodes the prompt once and reads each latent draft against the cached prompt, returning hidden-state feedback for the reasoner's bounded multi-round updates. Only the reasoner is trained via supervised fine-tuning and GRPO through the frozen LLM without intermediate supervision, leaving native CoT intact. Across five benchmarks and three frozen backbones (1.5B-8B), LoopIn is: (1) accurate, outperforming efficient-reasoning and open-loop baselines with up to +3.5 Pass@1 and +7.7 Pass@4 (+11.2 out-of-domain) over native CoT; (2) efficient, cutting latency and tokens by over 27% versus Latent Reasoning Tuning with constant KV-cache memory; and (3) feedback-driven, losing up to 7.6 Pass@1 points without live feedback.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Qing-Yuan Shi, Zhi-Hui Zhan, Jun Zhang
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
