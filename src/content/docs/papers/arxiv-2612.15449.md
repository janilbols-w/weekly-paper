---
title: "Time-Domain Similarity Search on a Reconfigurable CAM with Latch-Based Top-1 and Fixed-Radius Selection"
description: "Similarity search includes pairwise distance computation followed by top candidate selection, is critical in any classification tasks spanning classical machine learning to advanced large language model."
---

**评分：42/100** · AI 基础设施 > 集群与资源系统 > 网络、RDMA 与互联

[论文原文](https://arxiv.org/abs/2612.15449) · [PDF](https://arxiv.org/pdf/2612.15449)

## 一句话摘要

Similarity search includes pairwise distance computation followed by top candidate selection, is critical in any classification tasks spanning classical machine learning to advanced large language model.

## 为什么值得关注

待编辑增强。

## 摘要原文

Similarity search includes pairwise distance computation followed by top candidate selection, is critical in any classification tasks spanning classical machine learning to advanced large language model. In this work, we present an energy efficient, fast and scalable time-domain similarity search engine with three contributions. First, a reconfigurable chunk interconnect supports variable vector dimensions with multiple connection configurations, reducing transmission-gate count by 79.2% versus all-to-all connection for 16 CAM chunks with 4 max connection per row. Second, a top-1 selection circuit operates directly on time-domain distances, using triggered level-sensitive latches that require fewer transistors than edge-triggered latches and provide a tunable latching window. Third, a counter-controlled latching window enables fixed-radius search, retrieving all neighbors within a programmable time-distance of the top-1 candidate. Implemented in TSMC 28nm, we achieves 2.1 ns latency and 0.51 pJ/search, with 7.4x lower energy and 17.4x smaller area than Winner-Takes-All (WTA) tree baseline at matched accuracy of 92% on CIFAR-10.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: interconnect
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Md Mizanur Rahaman Nayan, Azad J Naeemi
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
