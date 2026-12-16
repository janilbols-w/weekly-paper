---
title: "Why Use Rollouts Only Once? Encore: Efficient On-Policy Distillation with Anchored Rollout Reuse"
description: "On-policy distillation (OPD) is an effective way to transfer the capabilities of a large language model to a smaller one: the student model is trained on its own rollouts, with the teacher scoring every token."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.20324) · [PDF](https://arxiv.org/pdf/2612.20324)

## 一句话摘要

On-policy distillation (OPD) is an effective way to transfer the capabilities of a large language model to a smaller one: the student model is trained on its own rollouts, with the teacher scoring every token.

## 为什么值得关注

待编辑增强。

## 摘要原文

On-policy distillation (OPD) is an effective way to transfer the capabilities of a large language model to a smaller one: the student model is trained on its own rollouts, with the teacher scoring every token. Existing OPD methods sample a fresh batch of rollouts for every update and use it only once. As a result, sampling and teacher scoring take most of the training time. Does a rollout have to be discarded \emph{only} after one update? We propose Encore, a drop-in speed-up for OPD that reuses each batch for several passes. Since each reused pass moves the student further from the rollouts it trains on, Encore clips the importance ratio between the current student and the one that sampled the batch, as in PPO, to keep the two close. Across OPD and several of its variants on two 1.7B students, Encore with 2 to 8 passes trains up to 4.4x faster and matches the accuracy of single-pass training on three math benchmarks. Simply repeating the standard update on the same batch overshoots instead: the response length swings and accuracy degrades. We then investigate why OPD tolerates reuse so well, and find that its gradients agree across batches (cosine 0.98 at the start of training, and well above RL throughout), so another pass over a batch does much of the work of a fresh one. In RL with a verifiable reward, this agreement is missing, and Encore loses half or more of the gain of single-pass training. Our findings motivate a closer study of the learning dynamics of OPD and RL, and more effective use of model rollouts.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yu Fei, Simin Fan, Genglin Liu, Feng Yao, Jingbo Shang, Sameer Singh
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
