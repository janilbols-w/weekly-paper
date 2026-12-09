---
title: "NOVA Nonlinearity Optimization Via Adaptation"
description: "Analog in-memory computing (IMC) has emerged as a promising approach for energy-efficient deep neural network inference by alleviating the cost of data movement."
---

**评分：43/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.08007) · [PDF](https://arxiv.org/pdf/2612.08007)

## 一句话摘要

Analog in-memory computing (IMC) has emerged as a promising approach for energy-efficient deep neural network inference by alleviating the cost of data movement.

## 为什么值得关注

待编辑增强。

## 摘要原文

Analog in-memory computing (IMC) has emerged as a promising approach for energy-efficient deep neural network inference by alleviating the cost of data movement. In particular, analog IMC platforms can execute multiply-accumulate (MAC) operations at femtojoule-scale energy, offering orders-of-magnitude higher energy efficiency than conventional GPU-based accelerators. Despite this advantage, analog IMC suffers from inherent hardware nonidealities, especially systematic nonlinear behavior, which can lead to substantial accuracy loss during inference. In this work, we present \textit{NOVA} (Nonlinearity Optimization Via Adaptation), a hardware-aware adaptation framework that aligns pretrained neural networks with the nonideal computation characteristics of analog IMC hardware. NOVA first models accelerator-specific nonlinear MAC behavior and then incorporates this model into a lightweight, selective fine-tuning procedure applied only to the most sensitive layers. This strategy enables effective adaptation to hardware-induced nonlinearity while incurring no additional cost at inference time. We further propose architectural enhancements that shorten the adaptation process, reducing fine-tuning time by up to 23.4\% on average. NOVA is broadly applicable to analog IMC accelerators that exhibit nonlinear MAC responses. Experimental results on ResNet32, MobileNetV2, LeNet5, and Vision Transformer (ViT) show that NOVA improves Top-1 accuracy by up to 26.27\% compared with conventional fine-tuning and surpasses prior hardware-aware adaptation methods by 4.17\% on average.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator, hardware-aware
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Nezam Rohbani, Mohammad Parsa Abedi, Paria Darbani, Pejman Lotfi-Kamran, Adrian Cristal Kestelman, Osman Unsal
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
