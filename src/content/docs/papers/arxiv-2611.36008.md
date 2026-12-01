---
title: "Experience-Driven Online Learning for Agentic Recommender Systems"
description: "Large language models have enabled a new generation of agentic recommender systems, where recommendation can be formulated as an interactive decision-making process."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.36008) · [PDF](https://arxiv.org/pdf/2611.36008)

## 一句话摘要

Large language models have enabled a new generation of agentic recommender systems, where recommendation can be formulated as an interactive decision-making process.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models have enabled a new generation of agentic recommender systems, where recommendation can be formulated as an interactive decision-making process. However, most existing approaches learn either from offline training on historical interaction data or through reward-guided optimization, making it difficult to learn continually from post-deployment interactions. This limitation is amplified in dynamic recommendation environments, where evolving user preferences and interaction patterns generate rich and structured feedback that is difficult to faithfully capture with scalar reward proxies alone. This raises a fundamental question: how can rich interaction trajectories be transformed into reusable knowledge for continual improvement? To address this issue, we propose Online Experience-Driven Agentic Recommendation (OEAR), which introduces experience as an intermediate form of reusable knowledge that bridges interaction and model improvement. OEAR extracts transferable experiences from runtime agent interactions and internalizes them into agent backbones through on-policy experience distillation. Across successive learning rounds, updated agents generate new interaction trajectories that in turn provide supervision for subsequent improvement, forming a closed interaction-learning loop. Extensive experiments on three benchmarks show that OEAR consistently outperforms existing baselines in both recommendation and user simulation, with performance improving progressively over successive online learning rounds.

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

- 作者：Xin Xia, Junliang Yu, Min Gao, Hongzhi Yin, Shane Culpepper
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
