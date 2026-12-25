---
title: "Pruning Awakens the Jailbreak: Training-Free Pruning-Activated Backdoors in Safety-Aligned Language Models"
description: "We introduce PAJ (Pruning Awakens the Jailbreak), a training-free, pruning-activated jailbreak: a supply-chain attack that embeds a dormant vulnerability into an open-weight large language model (LLM) via only closed-form weight edits, without fine-tuning."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.38785) · [PDF](https://arxiv.org/pdf/2612.38785)

## 一句话摘要

We introduce PAJ (Pruning Awakens the Jailbreak), a training-free, pruning-activated jailbreak: a supply-chain attack that embeds a dormant vulnerability into an open-weight large language model (LLM) via only closed-form weight edits, without fine-tuning.

## 为什么值得关注

待编辑增强。

## 摘要原文

We introduce PAJ (Pruning Awakens the Jailbreak), a training-free, pruning-activated jailbreak: a supply-chain attack that embeds a dormant vulnerability into an open-weight large language model (LLM) via only closed-form weight edits, without fine-tuning. The released model keeps the attack success rate (ASR) low on standard safety benchmarks, close to the unmodified model, but applying standard pruning automatically activates the hidden exploit, causing the model to comply with harmful requests. The attack exploits the linear geometry of refusal by placing an injection on pruning-resistant weights and a cancelling repair on pruning-sensitive weights, both computed in closed form from cached activations. Across four models and three pruning algorithms, ASR increases sharply after pruning while performance on MMLU, HellaSwag, and ARC remains close to the unmodified baseline. Crucially, embedding vulnerabilities with PAJ is cheap and possible even without a GPU.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ziyad Fahoum, Ameen Ali, Lior Wolf, Mahmood Sharif
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
