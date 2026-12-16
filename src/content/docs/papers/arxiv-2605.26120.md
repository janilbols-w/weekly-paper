---
title: "Joint Token Selection and Resource Optimization for Communication-efficient Split Federated Fine-tuning in Edge Intelligence"
description: "Deploying Transformer-based vision models on resource-limited mobile devices at the network edge is severely constrained by hardware limitations and dynamic wireless environments."
---

**评分：42/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2605.26120) · [PDF](https://arxiv.org/pdf/2605.26120)

## 一句话摘要

Deploying Transformer-based vision models on resource-limited mobile devices at the network edge is severely constrained by hardware limitations and dynamic wireless environments.

## 为什么值得关注

待编辑增强。

## 摘要原文

Deploying Transformer-based vision models on resource-limited mobile devices at the network edge is severely constrained by hardware limitations and dynamic wireless environments. While federated learning (FL) enables collaborative training without sharing raw data, strictly local fine-tuning of Transformer-based models remains computationally prohibitive for edge devices. Split federated learning (SFL) alleviates this burden by offloading deep layers to the edge server, yet it suffers from heavy communication overhead when transmitting high-dimensional activation tokens. To address this bottleneck, we propose ST-SFLora, a semantic-aware token utility-based split federated LoRA fine-tuning framework. We introduce a lightweight Token Utility Efficiency (TUE) metric to characterize the trade-off between preserving task-relevant token representations and reducing uplink latency. Based on TUE, we formulate a joint resource optimization problem that dynamically determines token selection, uplink bandwidth allocation, and transmit power under latency and energy constraints. The resulting mixed-integer nonconvex problem is efficiently solved via an alternating algorithm. Experiments demonstrate that ST-SFLora substantially reduces client-side memory usage and activation transmission overhead, while maintaining a favorable trade-off between communication efficiency and model performance.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: offloading
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Xianke Qiang, Zheng Chang, Geyong Min, Schahram Dustdar
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
