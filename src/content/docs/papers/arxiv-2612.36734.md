---
title: "Experts, Generalists, or Distillation? Reinforcement Learning Post-Training Recipes for Planning"
description: "LLMs have recently improved in their planning capabilities."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.36734) · [PDF](https://arxiv.org/pdf/2612.36734)

## 一句话摘要

LLMs have recently improved in their planning capabilities.

## 为什么值得关注

待编辑增强。

## 摘要原文

LLMs have recently improved in their planning capabilities. The biggest improvements have occurred since reasoning models came into play. However, the reason for this improvement is not fully understood. Training recipes used for frontier models are rarely available to the public, and their data mixtures are often kept secret. In this paper, we present empirical results with open-weight models to better understand how LLMs can improve their planning capabilities. We focus on reinforcement learning (RL) post-training, the training stage most frequently credited with improvements in reasoning tasks for LLMs. We study three different recipes for RL post-training. First, we study its use for training expert models, where one model is trained for a single domain. This is analogous to the most common approaches in planning, where we try to learn a heuristic function, a policy, or another source of knowledge targeted to a single domain. Second, we analyze the possibilities of training generalist models that are trained over multiple domains at once. Lastly, we study the recent multi-teacher on-policy distillation (MOPD) approaches. The idea is to combine the two previous approaches: we first train expert domain models and then we distill these models into a single generalist model. We run an empirical study of these three recipes on domains of the IPC 2023 Learning Track using two open-weight models, Gemma 4 E4B and Ministral 3 3B Reasoning. In our results, both the generalist and the distilled models outperform the experts across all tested comparisons, including when normalizing for compute and the number of training updates. Between the two, MOPD offers a low-cost way to unify existing experts while preserving shorter reasoning traces, while joint RL post-training generalizes further, especially on larger tasks and fresh unseen domains.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Augusto B. Corr\^ea, Luckeciano C. Melo, Andr\'e G. Pereira, Levi H. S. Lelis
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
