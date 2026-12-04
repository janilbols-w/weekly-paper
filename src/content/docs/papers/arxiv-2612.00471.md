---
title: "TERIM: Curriculum-Induced Compositional Specialists for Auditable Cooperative Multi-Agent Reinforcement Learning"
description: "We study whether cooperative multi-agent reinforcement learning (MARL) policies can be decomposed into named, reusable compositional primitives, and whether such a decomposition can be made interpretable at deployment."
---

**评分：42/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.00471) · [PDF](https://arxiv.org/pdf/2612.00471)

## 一句话摘要

We study whether cooperative multi-agent reinforcement learning (MARL) policies can be decomposed into named, reusable compositional primitives, and whether such a decomposition can be made interpretable at deployment.

## 为什么值得关注

待编辑增强。

## 摘要原文

We study whether cooperative multi-agent reinforcement learning (MARL) policies can be decomposed into named, reusable compositional primitives, and whether such a decomposition can be made interpretable at deployment. We introduce \TERIM, a multi-head cooperative MARL architecture in which $K=4$ specialist policy decoders are bootstrapped through a reward-shaped curriculum and then dynamically composed by a hierarchical selector, with the active head recorded at each timestep. Each specialist is named by construction, the composition trace is discrete and human-readable, and the trained policy is structurally amenable to inspection by a general-purpose language model. On SMACv2 Protoss 5v5, the full model had a higher mean win rate than the no-curriculum and shared-decoder variants in a 12-condition ablation suite, with substantial variation across seeds. A MAPPO baseline trained with the same interaction budget reaches $0.463\pm0.057$ versus $0.433\pm0.074$ for \TERIM{}, under the same interaction budget. The three-seed comparison does not establish performance equivalence or a reliable difference. Forced-head behavioral diagnostics indicate that the learned specialists retain spatial and targeting signatures partially aligned with their intended behaviors. An LLM-mediated case study illustrates how the recorded routing decisions can be inspected alongside actions and positions in ten episodes from one checkpoint. Code and seed-level results for the ablation study are available at https://github.com/koezgen/terim

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Kanat Ozgen
- 发布：2026-11-30；更新：2026-12-02
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/koezgen/terim](https://github.com/koezgen/terim)
- 阅读深度：metadata
