---
title: "LLMForge: Multi-Backend Hardware-Aware Neural Architecture Search with Infinite-Head Attention for Edge Language Models"
description: "Efficient language model deployment requires architectures that balance model quality with the energy and latency costs of the target hardware."
---

**评分：48/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2605.17653) · [PDF](https://arxiv.org/pdf/2605.17653)

## 一句话摘要

Efficient language model deployment requires architectures that balance model quality with the energy and latency costs of the target hardware.

## 为什么值得关注

待编辑增强。

## 摘要原文

Efficient language model deployment requires architectures that balance model quality with the energy and latency costs of the target hardware. We present LLMForge, a hardware-aware neural architecture search framework for pretrained language models. Its Infinite-Head Attention parameterization decouples query-head count from head dimensions and allows separate query/key and value widths. Together with variable key-value grouping and MLP widths, this defines a flexible search space for capacity allocation within and across layers. To evaluate candidates efficiently, LLMForge converts each pretrained model into an elastic supernet and jointly trains sampled subnetworks with shared weights, avoiding separate candidate training during search. Four interchangeable backends provide GPU measurements, accelerator modeling, joint model-chip optimization, and cost prediction from smartwatch measurements. Their cost evaluations guide multi-objective search alongside supernet validation loss, allowing the selected architectures to adapt to both the hardware backend and the optimization objectives. We evaluate the framework using five pretrained models spanning 135M-4B parameters. Across eight model-accelerator configurations, the search reduces modeled energy per token by a median of 8.4% relative to uniform scaling at matched supernet validation loss. Each supernet trains on at most 0.0082% of its base model's pretraining tokens, and on physical hardware the searched models lower measured energy per token by 7.6% on a Pixel Watch 5 and decode energy per token by 4.0 to 8.9% on an H100.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator, hardware-aware
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Xinting Jiang, Junyi Luo, Ruichen Qi, Quan Cheng, Kauna Lei, Ben Laurie, Gregory Kielian, Mehdi Saligane
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
