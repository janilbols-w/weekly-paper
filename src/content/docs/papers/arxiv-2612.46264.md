---
title: "CapsuleGQA: Group-Adaptive Attention Decoding on Multi-HBM Arm SME Servers"
description: "Grouped-query attention (GQA) decoding is the core computational stage of large language model (LLM) inference serving."
---

**评分：41/100** · LLM 高效推理 > Serving 与分布式推理 > Batching 与请求调度

[论文原文](https://arxiv.org/abs/2612.46264) · [PDF](https://arxiv.org/pdf/2612.46264)

## 一句话摘要

Grouped-query attention (GQA) decoding is the core computational stage of large language model (LLM) inference serving.

## 为什么值得关注

待编辑增强。

## 摘要原文

Grouped-query attention (GQA) decoding is the core computational stage of large language model (LLM) inference serving. Generating each token requires rescanning the growing key-value (KV) cache, placing high demands on memory bandwidth and matrix computation efficiency. Servers equipped with the Arm Scalable Matrix Extension (SME) and multiple high-bandwidth memory (HBM) domains combine high bandwidth with outer-product compute capability to accelerate decoding. However, existing implementations use fixed tile layouts that leave many SME tiles idle under narrow query groups. Whole-request scheduling also leaves many cores idle at low concurrency and causes load imbalance across HBM domains under variable request lengths. We propose CapsuleGQA, a GQA decoding framework for multi-HBM Arm SME servers that co-designs group-adaptive intra-core computation with multi-domain hierarchical scheduling. CapsuleGQA packs consecutive keys and values into KV capsules matched to both outer products. It adapts intra-core tile layouts and online softmax computation to query group width, reducing redundant outer products and separate transposes. At capsule granularity, a hierarchical scheduler then coordinates inter-domain data placement with intra-domain task assignment to preserve local HBM accesses and many-core load balance. On a 592-core Arm SME server with 16 HBM domains, CapsuleGQA achieves speedups of $1.211\times$ to $18.249\times$ over the current SOTA baseline across 20 GQA decoding workloads.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: request scheduling
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Chenyang Huang, Hang Cao, Hualun Zhu, Qinghua Yu, Yi He
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
