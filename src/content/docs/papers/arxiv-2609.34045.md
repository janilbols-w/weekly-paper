---
title: "Kafila: Serving Large Language Models on a Trusted Set of Heterogeneous Commodity Machines"
description: "Large language models with tens of billions of parameters exceed the memory of a single consumer machine, but often fit in the combined memory of the machines that a small group of users owns."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2609.34045) · [PDF](https://arxiv.org/pdf/2609.34045)

## 一句话摘要

Large language models with tens of billions of parameters exceed the memory of a single consumer machine, but often fit in the combined memory of the machines that a small group of users owns.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models with tens of billions of parameters exceed the memory of a single consumer machine, but often fit in the combined memory of the machines that a small group of users owns. Existing decentralized inference systems replicate each part of the model across many peers of an open swarm and route requests around slow peers. A group restricted to trusted machines lacks this redundancy. Its slowest device bounds pipeline throughput, and the set of participating devices and the division of the model must be fixed before serving begins. To tackle this, we propose Kafila which includes a session protocol that forms a pipeline from behind network address translation services without router configuration, and a planner that decides which computers/servers take part. It decides how the model is divided and which drafter to use for speculative decoding, from the measured network. Its goal is to maximize the end-user throughput. On three testbeds with varying network latencies, Kafila's block placement shortens the slowest stage by up to 5.2 times compared to uniform division and 3.0 times compared to memory-proportional division. On seven consumer machines across four continents, Kafila serves Llama-3.3-70B 3.6 times faster than a private Petals swarm deployment, with the first token received six times faster.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 5 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Murtaza Rangwala, Richard O. Sinnott, Rajkumar Buyya
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
