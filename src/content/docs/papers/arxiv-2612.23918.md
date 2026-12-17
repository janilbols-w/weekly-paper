---
title: "SpeCo: Unifying Draft Model Training for Speculative Decoding"
description: "Speculative decoding accelerates large language model (LLM) inference and rollout-intensive workflows such as reinforcement learning (RL)."
---

**评分：58/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.23918) · [PDF](https://arxiv.org/pdf/2612.23918)

## 一句话摘要

Speculative decoding accelerates large language model (LLM) inference and rollout-intensive workflows such as reinforcement learning (RL).

## 为什么值得关注

待编辑增强。

## 摘要原文

Speculative decoding accelerates large language model (LLM) inference and rollout-intensive workflows such as reinforcement learning (RL). However, newly released target models require standalone drafter training, while policy updates during RL may rapidly degrade fixed drafters. We introduce SpeCo, a unified framework supporting both standalone pre-training and online co-training alongside iteratively updated RL policies. For standalone training, SpeCo decouples target feature generation from drafter optimization via asynchronous execution and reference-based delivery. For online co-training, SpeCo reuses rollout responses and captures target features during existing old-policy computations, eliminating redundant forward passes. Furthermore, acceptance-guided control and coordinated weight publication minimize adaptation overhead across synchronous and asynchronous RL, while Bubble Time overlaps drafter updates with rollout idle windows. By reusing RL computation and hiding adaptation overhead, SpeCo accelerates RL training while producing an optimized drafter on the fly. Experiments with Qwen3-8B demonstrate that SpeCo achieves rollout and end-to-end training-step speedups of $2.80\times$ and $1.50\times$ on GPUs, and $2.68\times$ and $1.58\times$ on NPUs, respectively, including all online adaptation costs. In standalone training, SpeCo matches mainstream acceptance lengths across two hardware platforms and five datasets, while timing measurements further exhibit modestly lower training step latency and reduced data waiting overhead. Code is released at https://github.com/verl-project/verl-SpeCo.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 22 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 11 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: draft model, speculative decoding
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Peixiang Tan, Shuang Li, Runping Chen, Shuai Yuan, Jihuan Li, Yiran Xiong, Hengan Zhou, Minjie Zhang, Zeyong Cai, Yunxing Chen, Beirong Zhou, Meiqing Zhang
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/verl-project/verl-SpeCo](https://github.com/verl-project/verl-SpeCo)
- 阅读深度：metadata
