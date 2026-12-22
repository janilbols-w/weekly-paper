---
title: "Learning from What Users Do Not Say: Self-Evolving Assistants by Internalizing Latent Thoughts"
description: "Large language models (LLMs) are increasingly used as interactive assistants, yet their ability to understand users remains limited by partial observability: user utterances often reveal only incomplete information about the underlying intents, preferences, and concerns."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.30186) · [PDF](https://arxiv.org/pdf/2612.30186)

## 一句话摘要

Large language models (LLMs) are increasingly used as interactive assistants, yet their ability to understand users remains limited by partial observability: user utterances often reveal only incomplete information about the underlying intents, preferences, and concerns.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) are increasingly used as interactive assistants, yet their ability to understand users remains limited by partial observability: user utterances often reveal only incomplete information about the underlying intents, preferences, and concerns. In this paper, we study whether such latent user information can serve as privileged supervision during training and be internalized into the assistant for real-world interactions. We propose OASIS, a three-stage framework that learns from latent user thoughts without relying on a stronger teacher model. OASIS first uses user simulators to expose latent user states for supervised cold-start training, and then performs on-policy asymmetric self-distillation, where the same assistant learns from the information gap between a privileged view with latent thoughts and an observable view with dialogue only. Experiments on open-ended general assistance and goal-oriented commercial customer service show that OASIS consistently improves assistant performance across model scales and evaluation settings, with on-policy self-distillation providing up to 52.4% and 22% further improvements over the SFT initialization on WildBench and DianJin-CSC, respectively. These results demonstrate that latent user information can be effectively internalized into the assistant through asymmetric self-distillation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jiawei Chen, Ruotong Pan, Boxi Cao, Yunfei Zhang, Lingdi Kong, Wenwu Ou, Xianpei Han, Le Sun, Xiangyu Wu, Hongyu Lin
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
