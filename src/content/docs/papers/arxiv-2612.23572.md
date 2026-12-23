---
title: "UniMS: Unified Bidirectional Modeling of Molecules and Mass Spectra"
description: "Identifying unknown small molecules from tandem mass spectra and predicting spectra from molecular structures are complementary tasks with conflicting representation requirements: identification benefits from robustness to changing experimental conditions, whereas simulation must capture how collision energy and ionization chemistry alter fragmentation."
---

**评分：42/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.23572) · [PDF](https://arxiv.org/pdf/2612.23572)

## 一句话摘要

Identifying unknown small molecules from tandem mass spectra and predicting spectra from molecular structures are complementary tasks with conflicting representation requirements: identification benefits from robustness to changing experimental conditions, whereas simulation must capture how collision energy and ionization chemistry alter fragmentation.

## 为什么值得关注

待编辑增强。

## 摘要原文

Identifying unknown small molecules from tandem mass spectra and predicting spectra from molecular structures are complementary tasks with conflicting representation requirements: identification benefits from robustness to changing experimental conditions, whereas simulation must capture how collision energy and ionization chemistry alter fragmentation. Existing approaches typically train separate specialist models--often chaining external formula predictors, fingerprint encoders, forward simulators, and generators--limiting information transfer between forward and inverse modeling. We introduce UniMS, a unified bidirectional model that addresses this tension via shared peak-set and molecular-graph Transformers paired with task-specific low-rank adapters. Within one checkpoint and with zero external learned predictors at inference, UniMS performs mass retrieval, formula retrieval, exact-mass forward simulation, and database-free de novo generation both with and without a known chemical formula. Its internal forward simulator closes the loop between forward and inverse modeling: the same simulator generates synthetic exact-mass training spectra for 8.9 million unlabeled molecules and verifies candidate structures at inference alongside peak-atom alignment and an embedded Set-Transformer ranker. On MassSpecGym, UniMS reaches 20.35% Top-10 known-formula and 12.90% Top-10 unknown-formula de novo accuracy, 57.44% full-test mass retrieval Hit@1, and 0.5447 Jensen-Shannon similarity on the simulation challenge, advancing retrieval, leading distribution agreement, and setting new state of the art for database-free structure elucidation. Code is available at https://github.com/Lee612-1/UniMS.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Yanting Li, Lei Wang, Wen-Cai Ye, Enyan Dai, Li Liu
- 发布：2026-12-16；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/Lee612-1/UniMS](https://github.com/Lee612-1/UniMS)
- 阅读深度：metadata
