---
title: "A Few GPUs, A Whole Lotta Scale: Faithful LLM Training Emulation with PrismLLM"
description: "Large language model (LLM) training today runs on clusters spanning thousands of GPUs."
---

**评分：46/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2605.15617) · [PDF](https://arxiv.org/pdf/2605.15617)

## 一句话摘要

Large language model (LLM) training today runs on clusters spanning thousands of GPUs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model (LLM) training today runs on clusters spanning thousands of GPUs. While this scale enables rapid model advances, developing, debugging, and performance-tuning the training infrastructure inevitably become complex and costly. This is because engineers often need to reproduce production behaviors or evaluate optimizations, thereby demanding frequent and even exclusive access to production-scale clusters---which becomes increasingly hard given that the majority of GPUs are already committed to production workloads. Simulation relies on complex performance models that are difficult to maintain, and downscaled experiments often fail to capture scale-dependent behaviors. We present PrismLLM, a system that decouples large-scale execution from large physical clusters, enabling engineers to run and observe ranks of interest with faithful at-scale behavior using only a few GPUs. PrismLLM constructs a high-fidelity execution representation by capturing computation, communication, and dependencies via context switching, while measuring and aligning timings across ranks via a slicing-based approach. Using this representation, PrismLLM performs hybrid emulation in which selected ranks execute the original program while the remaining ranks are replayed as virtual participants. Experiments on large-scale LLM training workloads show that PrismLLM accurately emulates performance and memory behavior, achieving only 0.58% average error in iteration time, 0.65% under straggler effects, and less than 0.01% error in peak GPU memory usage. PrismLLM can emulate clusters of up to 8192 GPUs using fewer than 1% of the physical GPUs required by the original deployment. In production, we build a training configuration tuning loop driven by PrismLLM, reducing evaluation GPU hours by 87.5% and outperforming expert-tuned baselines by up to 3.10% for online training tasks.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 15 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Boyi Jia, Shaoke Xi, ChonLam Lao, Jiaqi Gao, Chenlin Xie, Wenting Shen, Jiamin Cao, Erci Xu, Ang Wang, Ennan Zhai
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
