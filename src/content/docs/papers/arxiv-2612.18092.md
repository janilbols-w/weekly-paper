---
title: "Unison: Unifying Weight Synchronization and Weight Offloading for LLM RL Post-Training via CXL Memory Pool"
description: "Reinforcement learning (RL) post-training of large language models runs a trainer and rollout workers on dedicated GPUs, so the rollout workers must obtain the updated weights after every update."
---

**评分：49/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.18092) · [PDF](https://arxiv.org/pdf/2612.18092)

## 一句话摘要

Reinforcement learning (RL) post-training of large language models runs a trainer and rollout workers on dedicated GPUs, so the rollout workers must obtain the updated weights after every update.

## 为什么值得关注

待编辑增强。

## 摘要原文

Reinforcement learning (RL) post-training of large language models runs a trainer and rollout workers on dedicated GPUs, so the rollout workers must obtain the updated weights after every update. We observe that the weight transfer in existing RL systems is highly inefficient: it moves bytes that the reader does not need, moves weights that do not change, and moves offloaded bytes unnecessarily. We argue that weight synchronization should be treated as a weight sharing problem, not a weight transfer problem. We present Unison, a unified weight pool: one copy of the weights in a CXL memory pool serving as both the trainer's offload tier and weight sharing tier. The trainer updates the copy in place, and each rollout worker reads only its own shard of each tensor, or only the changed elements, without the need of building a communication group or a predetermined transfer plan. We implement Unison and evaluate it on a multi-node GPU cluster with a real CXL memory pool. Compared to state-of-the-art weight transfer systems, Unison shortens the weight synchronization time by up to 4.0x with 400 Gbps RDMA and 5.2x with 200 Gbps RDMA on full weight synchronization, and by up to 7.8x and 109x on sparse weight synchronization.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 22 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: memory pool, offloading
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Xi Wang, Yizhuo Liang, Taeyoon Kim, Vinicius Petrucci, Felippe Vieira Zacarias, Myeongjae Jeon, Seo Jin Park, Dong Li
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
