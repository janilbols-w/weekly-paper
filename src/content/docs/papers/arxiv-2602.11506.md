---
title: "From Throughput to Deployment Decisions: Roofline-Based Diagnosis for On-Device LLM Inference"
description: "On-device large language model inference is increasingly used in industrial NLP systems, but deployment decisions remain difficult to make from latency or throughput alone."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2602.11506) · [PDF](https://arxiv.org/pdf/2602.11506)

## 一句话摘要

On-device large language model inference is increasingly used in industrial NLP systems, but deployment decisions remain difficult to make from latency or throughput alone.

## 为什么值得关注

待编辑增强。

## 摘要原文

On-device large language model inference is increasingly used in industrial NLP systems, but deployment decisions remain difficult to make from latency or throughput alone. These metrics show how fast a model runs, yet they hide the physical reason for that performance. Therefore, we present RooflineDiag, a Roofline-based framework that diagnoses on-device LLM inference by relating measured performance to the memory and compute limits of the target hardware. The framework estimates operational intensity for each deployment and uses it to identify whether the model is constrained by bandwidth, compute or poor hardware fit. It also summarizes memory pressure and optimization headroom through model-hardware diagnostic measures. Experiments across representative on-device settings show that workload shape often determines the bottleneck regime. They further explain why quantization is most useful for memory-bound generation, why deeper models can encounter an early memory wall and why KV-efficient attention improves hardware utilization. Our RooflineDiag turns raw deployment measurements into practical guidance for on-device model selection and optimization.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 13 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zhen Bi, Xueshu Chen, Luoyang Sun, Yuhang Yao, Yan Wang, Qing Shen, Jungang Lou, Cheng Deng
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
