---
title: "LMSysDojo: Building Scalable Analytical Agents for Optimizing LLM Serving Systems"
description: "Complex real-world computing systems are hard to optimize because their performance emerges from many interacting components and depends on the hardware and workloads they serve."
---

**评分：45/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.31405) · [PDF](https://arxiv.org/pdf/2612.31405)

## 一句话摘要

Complex real-world computing systems are hard to optimize because their performance emerges from many interacting components and depends on the hardware and workloads they serve.

## 为什么值得关注

待编辑增强。

## 摘要原文

Complex real-world computing systems are hard to optimize because their performance emerges from many interacting components and depends on the hardware and workloads they serve. We introduce LMSysDojo, a toolkit that reconstructs sealed, reproducible playgrounds from merged performance pull requests in vLLM and SGLang: agents optimize live GPU deployments, and each patch is scored against the human expert's fix on the same setup. On the held-out LMSysDojo-100 splits, a Claude Code agent using Opus 5 reaches 57-60% of the expert's gain. Since a patch's worth is known only after costly deployment and measurement, we propose gap analysis: an analyzer locates a bottleneck, proposes a mechanism, and predicts its gain before an implementer builds it. Parallel gap analysis samples many analyses but implements and measures only the best-predicted one; structured gap analysis makes each prediction an executable program over profiles, evidence, and assumptions; iterative gap analysis checks and refines predictions before selection. With ten parallel tracks, iterative gap analysis reaches 73-83% of the expert's gain, and with fifty it reaches 103.8% on the held-out post-cutoff split. The playgrounds also support analysis reinforcement learning (RL): training only the analyzer, with the implementer frozen because it barely affects the outcome, raises the share of rollouts that carry a learning signal from 0% for a whole-solver policy to 67%. For the remaining GPU contention and long, uneven rollouts, we build an elastic, asynchronous infrastructure with $4.7\times$ the training throughput of a synchronous loop on the same nodes. The trained Qwen3.5-9B analyzer matches an untrained Qwen3.5-27B. Project website: https://lmsysdojo.github.io

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 3 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Junyan Cheng, Xingqi Cui, Kaiqiang Xu, Chun-Liang Li, Tomas Pfister, Jinsung Yoon, Rui Meng
- 发布：2026-12-22；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
