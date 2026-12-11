---
title: "Beyond the Homogeneity Wall: A System-Level Perspective on Emerging Accelerators for Heterogeneous Agent Serving Clusters"
description: "Over the past three years, academic researchers have proposed more than 150 accelerator designs for AI inference, and 48 hardware vendors and startups have announced approximately 500 accelerators."
---

**评分：42/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](http://arxiv.org/abs/2612.15798v1) · [PDF](https://arxiv.org/pdf/2612.15798v1)

## 一句话摘要

Over the past three years, academic researchers have proposed more than 150 accelerator designs for AI inference, and 48 hardware vendors and startups have announced approximately 500 accelerators.

## 为什么值得关注

待编辑增强。

## 摘要原文

Over the past three years, academic researchers have proposed more than 150 accelerator designs for AI inference, and 48 hardware vendors and startups have announced approximately 500 accelerators. Few studies, however, examine how these accelerators perform in large, interconnected serving systems. We present QuettaSim, a composable framework for cluster-scale LLM serving simulation that enables system-level evaluation of existing and emerging accelerators. QuettaSim extrapolates from a small set of kernel-level measurements to predict end-to-end latency, throughput, power, and cost for realistic multi-turn workloads. It explores parallelization strategies, hierarchical KV caching, PD/AF/PDAF disaggregation, and speculative decoding. We validate QuettaSim using more than 10,000 profiling runs covering 16 device types from five vendors, measurements from a production-scale 96-GPU cluster, and real human-agent traces spanning six task types and multiple modalities, including language, image, video, and speech generation. We then use published specifications to simulate more than 100 types of commercially available and emerging accelerators. Our simulations identify a performance limit for clusters built from a single hardware type today, which we call the homogeneity wall. Heterogeneous deployments can surpass this limit by assigning different devices to the serving stages they execute most efficiently.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Haoran Wu, Can Xiao, Hanzhang Shen, Keran Zheng, Youhe Jiang, Zeyu Cao, Kevin Wong, Cheuk Hang Lau, Zhiwen Mo, Yu Gao, Songqi Wang, Jiayi Nie, Jianyi Cheng, Robert Mullins, Ilia Shumailov, Aaron Zhao
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
