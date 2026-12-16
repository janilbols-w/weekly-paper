---
title: "ProSwiftSNNI: Memory-Aware Scheduling for Distributed Secure Neural Network Inference under Network Constraints"
description: "Secure Neural Network Inference (SNNI) allows a Client and a Server to run a neural network on the Client's private input without revealing the Client's private input to the Server or the model weights to the Client."
---

**评分：41/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.20654) · [PDF](https://arxiv.org/pdf/2612.20654)

## 一句话摘要

Secure Neural Network Inference (SNNI) allows a Client and a Server to run a neural network on the Client's private input without revealing the Client's private input to the Server or the model weights to the Client.

## 为什么值得关注

待编辑增强。

## 摘要原文

Secure Neural Network Inference (SNNI) allows a Client and a Server to run a neural network on the Client's private input without revealing the Client's private input to the Server or the model weights to the Client. Function Secret Sharing (FSS)-based SNNI frameworks use single-use cryptographic assets that a trusted Dealer generates during an offline preprocessing phase. Each request consumes one cryptographic asset during the online inference phase. In distributed SNNI, the Dealer and the Server run on separate nodes. Each request therefore requires cross-node staging. The Dealer generates a cryptographic asset and delivers the corresponding cryptographic keys to the Server and the Client. Generating cryptographic assets ahead of demand reduces staging delays but requires sufficient storage capacity. Existing schedulers, such as SwiftSNNI, assume that the Dealer and the Server are co-located on a single machine. They do not account for cross-node delivery time and storage constraints. We present ProSwiftSNNI, the first memory-aware scheduler for concurrent SNNI in distributed settings that treats cross-node staging of cryptographic assets as a serving-scheduling problem. It runs the underlying SNNI protocol without modification. ProSwiftSNNI serves requests using a reserve of pre-generated cryptographic assets to avoid on-demand generation on reserve-hits. It also coordinates cryptographic asset generation, its cross-node delivery, and online inference phase under storage and memory constraints. We evaluate ProSwiftSNNI on a multi-node testbed across LAN, WiFi, 5G, and WAN. Compared with the MS-SHARK baseline, ProSwiftSNNI reduces average turnaround time by up to $10.5\times$ and increases throughput by up to $2.6\times$. It achieves a reserve-hit rate of 45-67% and reduces peak memory usage by up to 28.5%.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: online inference
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Kanwal Batool, Saleem Anwar, Francesco Regazzoni, Andy Pimentel, Zolt\'an \'Ad\'am Mann
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
