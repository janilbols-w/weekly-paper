---
title: "Distributed Inference of Mixers via Pipelined Lookup-table Encoding"
description: "Pipeline-parallel inference distributes the layers of a neural network over co-located edge devices, and every split point transmits the complete or compressed intermediate activation."
---

**评分：42/100** · LLM 高效推理 > Serving 与分布式推理 > 并行与通信

[论文原文](https://arxiv.org/abs/2611.39396) · [PDF](https://arxiv.org/pdf/2611.39396)

## 一句话摘要

Pipeline-parallel inference distributes the layers of a neural network over co-located edge devices, and every split point transmits the complete or compressed intermediate activation.

## 为什么值得关注

待编辑增强。

## 摘要原文

Pipeline-parallel inference distributes the layers of a neural network over co-located edge devices, and every split point transmits the complete or compressed intermediate activation. In this paper, we introduce a framework for pipeline-distributed inference of Mixer models that transmits one short integer code per token. Motivated by table-lookup inference, the proposed \method{} places every split point between the token-mixing and the channel-mixing sublayers of a Mixer layer. The sending device computes the token mixing and encodes every row of its output with a learned linear projection and fixed per-dimension thresholds. For short codes, the receiving device reads the channel-mixing output of every row from a table indexed by its code, which also absorbs the computations of a nonlinear decoder. For longer codes, for which the table would not fit in the memory of the receiving device, it decodes every row and computes the channel-mixing sublayer as an ordinary layer. In our experiments with MLP-Mixer-B/16 on image classification tasks and with Tiny Time Mixers on time-series forecasting tasks, we show that \method{} provides a trade-off between compression and accuracy. With two devices and the split point in the middle of the network, codes of $48$ bits per token, which transmit $512\times$ fewer bits than FP32 activations for MLP-Mixer-B/16, reduce the accuracy by at most $1.55\%$ and increase the forecasting error by at most $2.1\%$, and stronger compression leads to gradually larger losses. When the split point is placed after the first or the second layer, as in edge-to-cloud inference, the same codes reduce the accuracy by at most $0.68\%$ and increase the forecasting error by at most $1.8\%$.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distributed inference
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Alexandros Iosifidis
- 发布：2026-11-29；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
