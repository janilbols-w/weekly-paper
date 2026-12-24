---
title: "Duet: Harmonizing Compute and Memory Demands for LLM Decoding"
description: "The autoregressive decoding phase dominates the cost of serving large language models, and production systems execute it under continuous batching and prefill-decoding disaggregation."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.35933) · [PDF](https://arxiv.org/pdf/2612.35933)

## 一句话摘要

The autoregressive decoding phase dominates the cost of serving large language models, and production systems execute it under continuous batching and prefill-decoding disaggregation.

## 为什么值得关注

待编辑增强。

## 摘要原文

The autoregressive decoding phase dominates the cost of serving large language models, and production systems execute it under continuous batching and prefill-decoding disaggregation. In this setting, the operators of a transformer block respond to batching in opposite ways. The shared-weight fully connected (FC) layers share weights across requests and become compute-bound as the batch grows, while the private-KV attention operators stream a KV cache that is private to each request and remain memory-bound regardless of batch size. Executed sequentially, each class leaves idle exactly the resource the other needs. Current designs answer this by assigning the two classes to separate specialized devices, but resources cannot be shared across devices, so each must be provisioned for the peak demand of its own class. We present Duet, a hardware-software co-design that serves both classes on a single array. Duet introduces a fissionable systolic array, whose row-wise fission lines partition the array into fragments matched to the batched GEMMs of the FC layers and the per-request GEMVs of the attention operators; an inner-block pipeline, which decomposes a transformer block into four stages so that the two classes of different micro-batches overlap on one core; and a co-design exploration that searches the fission-line placement jointly with the schedule, attaining near-flexible performance with roughly one fifth of the lines. The execution time of a block thus shifts from the sum of the two stages toward their maximum, a gain drawn entirely from the compute and bandwidth bubbles that sequential execution leaves behind. Across four LLMs, Duet achieves average speedups of 13.29x over a systolic array and 1.73x over SAGAR, while reducing energy by 70.25% and 25.99% respectively. On a production serving trace, it further lowers the mean per-token latency by 12.5x over SAGAR.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 18 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Cong Guo, Xuanzeng Song, Bowen Duan, Haoxuan Shan, Chiyue Wei, Yuzhe Fu, Adnan Aziz, Hai Li, Yiran Chen
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
