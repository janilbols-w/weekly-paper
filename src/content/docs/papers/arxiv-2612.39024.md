---
title: "Continuous Authentication via Keystroke Biometrics with TempCharBERT"
description: "TempCharBERT combines a pre-trained language model with keystroke timing to verify users from natural free text, making it a strong candidate for continuous authentication."
---

**评分：41/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.39024) · [PDF](https://arxiv.org/pdf/2612.39024)

## 一句话摘要

TempCharBERT combines a pre-trained language model with keystroke timing to verify users from natural free text, making it a strong candidate for continuous authentication.

## 为什么值得关注

待编辑增强。

## 摘要原文

TempCharBERT combines a pre-trained language model with keystroke timing to verify users from natural free text, making it a strong candidate for continuous authentication. Deploying it requires both an evaluation protocol representative of a user population and a path from model scores to access decisions. We evaluate TempCharBERT across a 30-user cohort under a training regime with no duplicated or synthetic samples. A longer training budget reduces the average Equal Error Rate from 17% to 15%, and validation-based checkpointing and multi-objective hyperparameter optimisation then reduce it to 12%, with AUC improving for both tuning and held-out users. DET-curve and matched-FAR analyses confirm that these gains reflect improved score separation rather than threshold shifts. We then embed each per-user verifier in a continuous-authentication architecture in which successive typing windows produce genuine-user scores and a policy translates them into coordinated revocation across Keycloak and SAML applications. In a 100-trial benchmark, every impostor decision removed the user's Keycloak and Rocket.Chat sessions, with sub-second latency from scoring to logout. The result is a reproducible path from keystroke scoring to enforced access decisions.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 3 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpointing
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Miguel Carvalho Susano, Charles Carrington, Jos\'e Ribeiro, Leonel Santos
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
