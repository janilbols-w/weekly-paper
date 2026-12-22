---
title: "Lightweight and Scalable Transfer Learning Framework for Load Disaggregation"
description: "Non-Intrusive Load Monitoring (NILM) estimates appliance-level consumption from aggregate electrical measurements."
---

**评分：44/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2603.04998) · [PDF](https://arxiv.org/pdf/2603.04998)

## 一句话摘要

Non-Intrusive Load Monitoring (NILM) estimates appliance-level consumption from aggregate electrical measurements.

## 为什么值得关注

待编辑增强。

## 摘要原文

Non-Intrusive Load Monitoring (NILM) estimates appliance-level consumption from aggregate electrical measurements. Although deep learning has improved NILM accuracy, cross-domain generalization remains challenging because appliance characteristics vary across homes. Transfer learning enables adaptation with limited target data, but existing methods often lack deployment flexibility, edge suitability, or real-time scalability. This paper proposes RefQuery, a scalable multi-appliance NILM framework that conditions disaggregation on compact appliance fingerprints, allowing one shared model to serve multiple appliances. At a target home, RefQuery keeps the pretrained network frozen and learns only a compact per-appliance embedding. Experiments on three public datasets demonstrate that RefQuery delivers a strong accuracy-efficiency trade-off against accuracy-oriented and edge-oriented baselines. Compared with the most accurate Transformer-based baseline, RefQuery delivers comparable overall disaggregation accuracy while requiring approximately 90% less storage, adapting more than 100$\times$ faster, and incurring a substantially lower incremental online inference cost per appliance in terms of MFLOPs. On a Raspberry Pi 4, RefQuery achieves a mean single-appliance inference latency of 5.63 ms per mains window, further supporting its suitability as a practical solution for scalable, real-time NILM on resource-constrained edge devices.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: online inference
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：L. E. Garcia-Marrero, G. Petrone, E. Monmasson
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
