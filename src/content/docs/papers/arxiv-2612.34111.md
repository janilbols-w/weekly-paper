---
title: "Hierarchical Adaptive Token Offloading for Device-Edge Collaborative LLM Inference with Speculative Decoding"
description: "Intelligent end devices, such as robots, vehicles, and drones, increasingly require latency-sensitive and computation-intensive large language model (LLM) inference services."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.34111) · [PDF](https://arxiv.org/pdf/2612.34111)

## 一句话摘要

Intelligent end devices, such as robots, vehicles, and drones, increasingly require latency-sensitive and computation-intensive large language model (LLM) inference services.

## 为什么值得关注

待编辑增强。

## 摘要原文

Intelligent end devices, such as robots, vehicles, and drones, increasingly require latency-sensitive and computation-intensive large language model (LLM) inference services. Token offloading enables collaborative inference between end devices and edge servers across both prefill and decode. During prefill, prompt tokens are partitioned into chunks and routed to suitable nodes for processing and KV cache construction. During decode, speculative decoding allows device-side small models to generate draft tokens, which are offloaded to an edge-side target model for parallel verification. However, prefill and decode compete for shared computing, communication, and storage resources, while speculative decoding introduces frequent device-edge interactions and rapidly varying draft-token states. The scheduling machanism needs to simultaneously adapt to system-wide resource variations and fine-grained token-generation dynamics. In this article, we propose a hierarchical adaptive token offloading (HATO) framework for device-edge collaborative LLM inference. The framework maximizes system-wide token throughput subject to target-model output quality, device energy budgets, and per-request latency constraints. At the task level, a load-adaptive scheduler dynamically allocates resources between prefill and decode according to the system load and determines prompt-token chunk routing. Within the allocated decode resource budget, token-level scheduling adaptively controls draft-token offloading and pipelined multi-user verification during decode. Through a case study, we demonstrate the system-wide token throughput gains of HATO under varying system loads and increasing numbers of concurrent devices.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: offloading
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zengzipeng Tang, Yuxuan Sun, Jialin Dong, Sheng Zhou, Zhisheng Niu
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
