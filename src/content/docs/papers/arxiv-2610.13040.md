---
title: "Lightweight Time-Frequency Vibration Sensing for Consumer Device Condition Monitoring"
description: "Vibration-based condition monitoring has potential applications in consumer rotating devices, where diagnostic accuracy must be balanced against computational cost."
---

**评分：46/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2610.13040) · [PDF](https://arxiv.org/pdf/2610.13040)

## 一句话摘要

Vibration-based condition monitoring has potential applications in consumer rotating devices, where diagnostic accuracy must be balanced against computational cost.

## 为什么值得关注

待编辑增强。

## 摘要原文

Vibration-based condition monitoring has potential applications in consumer rotating devices, where diagnostic accuracy must be balanced against computational cost. This paper presents an artificial intelligence (AI)-assisted vibration sensing framework that employs the continuous wavelet transform (CWT) and Hilbert-Huang transform (HHT) to convert one-dimensional vibration signals into two-dimensional time-frequency representations (TFRs). Three neural classifiers, MobileNetV3-Small, ConvNeXt-Tiny, and the You Only Look Once version 11 classification model (YOLOv11-cls), are evaluated using public bearing benchmark datasets from Case Western Reserve University (CWRU), Paderborn University (PU), and Intelligent Maintenance Systems (IMS). The evaluation considers classification performance, preprocessing latency, parameter count, floating-point operations (FLOPs), checkpoint size, and central processing unit (CPU) inference latency. Experimental results show that CWT reduces preprocessing latency by approximately 82.8% compared with HHT on the tested desktop CPU. Among the evaluated models, MobileNetV3-Small provides the lowest computational complexity, with 2.54 million parameters and a mean CPU inference latency of 8.3 ms. These findings provide practical insights into accuracy-efficiency trade-offs for vibration-based condition monitoring in consumer electronics.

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

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Po-Heng Chou, Jen-Yu Chiu, Chun-Yu Yeh, Wei-Lung Mao, Walid Saad
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
