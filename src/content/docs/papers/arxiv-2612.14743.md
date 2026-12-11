---
title: "Clasp: Communication-Layer Address-Stable Pooling for Colocated RL Post-Training"
description: "In colocated reinforcement learning (RL) post-training of large language models, rollout and training phases take turns using the same GPUs."
---

**评分：40/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.14743) · [PDF](https://arxiv.org/pdf/2612.14743)

## 一句话摘要

In colocated reinforcement learning (RL) post-training of large language models, rollout and training phases take turns using the same GPUs.

## 为什么值得关注

待编辑增强。

## 摘要原文

In colocated reinforcement learning (RL) post-training of large language models, rollout and training phases take turns using the same GPUs. Each phase can leave gigabytes of per-GPU communication buffers resident while idle, limiting end-to-end RL throughput. We present Clasp, a communication memory virtualization framework for high-coverage, low-overhead communication buffer offloading that stays transparent to existing RL frameworks. Clasp releases idle buffers' physical memory during phase transitions while preserving the addresses and remote access keys needed to resume communication. It further reduces offload and restore times by managing buffers in bulk. Across diverse workloads and settings, Clasp reclaims over 95% of idle communication buffers and delivers up to $2.49\times$ the end-to-end RL throughput of representative baselines.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: offloading
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ziqian Liu, Xuan Zhang, Zhaoyi Li, Qihang Liu, Junhao Yang, Jingyuan Wang, Haoran Zhao, Jinzhu Wang, Hao Lu, Mingzhuo Chen, Xin Zhang, Yinben Xia, Xiang Li, Quan Wen, Zekun He, Yachen Wang, Xianneng Zou, Yibo Huang, Xin Tan, Yiming Qiu
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
