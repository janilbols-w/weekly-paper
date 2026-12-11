---
title: "Post-training LLMs could have parameter updates with power-law decayed spectra under Hadamard division"
description: "Large language models (LLMs) have demonstrated strong performance across diverse tasks."
---

**评分：46/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.11315) · [PDF](https://arxiv.org/pdf/2612.11315)

## 一句话摘要

Large language models (LLMs) have demonstrated strong performance across diverse tasks.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) have demonstrated strong performance across diverse tasks. A typical training process of LLMs includes pre-training and post-training, where full fine-tuning parameters in pre-trained LLMs during post-training incurs substantial computational costs. To reduce the costs, parameter-efficient fine-tuning methods such as low-rank adaptation represents parameter updates with low-rank matrices. However, whether this representation captures the structure of parameter updates observed in post-trained LLMs remains underexplored. By examining 138,884 modules across 42 pairs of pre-trained and post-trained LLMs, here we show that the parameter updates are of high rank and that Hadamard division between parameter update and elementwise power of pre-trained parameters possesses power-law decayed spectra with decay exponents larger than 3, implying that it has low numerical rank. Built on this finding, we introduce HaFT, which formulates parameter updates as Hadamard product between the power of pre-trained parameters and learnable low-rank matrices. On several benchmarks, HaFT matches or exceeds the performance of full fine-tuning while reducing peak GPU memory usage by 67.13%-79.95%. Under memory-constrained settings, HaFT achieves training throughput up to 46.14x higher than full fine-tuning. This work helps build a more sustainable and energy-efficient post-training process for LLMs by optimizing the performance-cost trade-off.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 16 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Qiushi Huang, Yu Zhang, Yang Chen, Shuhao Chen, Haonan Hu, Yunhao Gou, Bo Wu, Tom Ko, Yuhua Qian, Lilian Tang, Qiang Yang
- 发布：2026-12-07；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
