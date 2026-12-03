---
title: "TriSpark: A Sparse Ternary Spiking Transformer with Event-Driven Acceleration on Edge FPGAs"
description: "Spiking Transformers have shown strong potential for image classification, but their deployment on resource-constrained edge devices remains difficult due to the limited representation capability of binary spikes and the high computational cost of attention and projection layers."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.01314) · [PDF](https://arxiv.org/pdf/2612.01314)

## 一句话摘要

Spiking Transformers have shown strong potential for image classification, but their deployment on resource-constrained edge devices remains difficult due to the limited representation capability of binary spikes and the high computational cost of attention and projection layers.

## 为什么值得关注

待编辑增强。

## 摘要原文

Spiking Transformers have shown strong potential for image classification, but their deployment on resource-constrained edge devices remains difficult due to the limited representation capability of binary spikes and the high computational cost of attention and projection layers. In this work, we present TriSpark, a sparse ternary Spiking Transformer framework for FPGA edge platforms. TriSpark introduces ternary spikes into the Q/K/V branches to preserve positive and negative responses, while block-wise learnable scaling is employed to adjust the magnitude of attention outputs. RIA-guided 8:16 semi-structured weight pruning is further applied to the Q/K/V and MLP projection layers to reduce redundant computation and storage overhead while retaining important weights and preserving classification accuracy. TriSpark adopts an ExSpikeinspired event-driven architecture with nonzero event detection, 8:16 sparsity, and an attention core supporting positive and negative spike computation to translate spike and weight sparsity into practical hardware acceleration. Experimental evaluation demonstrates that TriSpark preserves classification accuracy while turning spike and weight sparsity into measured speed and energy gains. On a PYNQ-Z2 FPGA, TriSpark reaches an areanormalised energy efficiency of 10.32 GOPS/W/kLUTs, which is 1.46x and 2.8x higher than ExSpike and FireFly-T, and RIA 8:16 lowers its energy per image by 25% over dense weights.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning, sparsity
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jun Yang, Yingxuan Xiao, Feiyang Li, Tingyang Zou, Yumeng Cao, Changhong Li
- 发布：2026-12-02；更新：2026-12-02
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
