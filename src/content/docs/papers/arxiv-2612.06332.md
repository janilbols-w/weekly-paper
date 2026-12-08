---
title: "CORE-DRAFT: Cost-Reward Modeling for Draft Length Routing in Batched Speculative Decoding"
description: "Autoregressive large language model decoding advances one token per target-model step, leaving little parallel work within each request."
---

**评分：52/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.06332) · [PDF](https://arxiv.org/pdf/2612.06332)

## 一句话摘要

Autoregressive large language model decoding advances one token per target-model step, leaving little parallel work within each request.

## 为什么值得关注

待编辑增强。

## 摘要原文

Autoregressive large language model decoding advances one token per target-model step, leaving little parallel work within each request. Speculative decoding improves utilization by drafting multiple future tokens and verifying them together. However, the situation changes in large batches. Vanilla decoding already provides substantial parallelism across requests. Longer drafts then add work to the shared verification pass, while their marginal benefit becomes smaller. This makes draft-length selection a batch-level cost-reward tradeoff rather than an independent per-request choice. This work introduces \textbf{\textsc{CoRe-Draft}}, a cost-reward framework for draft length routing in batched speculative decoding. At each verification iteration, \textsc{CoRe-Draft} estimates the latency of each candidate batch action from workload features, and estimates each request's expected token progress from the draft model's token probabilities. It then solves a fractional optimization problem that chooses draft lengths for all active requests, jointly deciding both the size of the verification workload and its allocation across the batch. End-to-end evaluations across multiple target models and diverse datasets show that \textsc{CoRe-Draft} improves over a fixed 16-token draft-length policy on average for all target models at batch size 32, with \(12.2\%\)--\(44.6\%\) throughput gains.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 13 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: draft model, speculative decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zezhen Ding, Zean Han, Ruihan Lin, Jiheng Zhang
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
