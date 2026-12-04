---
title: "SoftmaxPIM: An HBM-Based PIM Architecture for Accelerating GeMV-Softmax Execution Pipeline"
description: "LLM inference is dominated by GeMV and softmax computations during attention."
---

**评分：45/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.04175) · [PDF](https://arxiv.org/pdf/2612.04175)

## 一句话摘要

LLM inference is dominated by GeMV and softmax computations during attention.

## 为什么值得关注

待编辑增强。

## 摘要原文

LLM inference is dominated by GeMV and softmax computations during attention. These computations impose substantial compute and memory bandwidth demands. Prior works have demonstrated that HBM-based PIM architectures effectively accelerate GeMV. However, softmax remains a critical bottleneck due to frequent data movement. In this work, we make the case for computing softmax operations in memory and integrate them with in-memory GeMV operations to provide a comprehensive in-memory LLM accelerator engine. We propose SoftmaxPIM, an in-HBM compute architecture that tightly integrates GeMV with a lightweight near-bank softmax unit. The proposed softmax unit employs an approximation-based softmax formulation that removes reduction operations, enabling the entire GeMV-softmax pipeline to execute within the HBM memory stack. By eliminating host-memory transfers, the proposed design significantly reduces softmax latency. Our simulation results demonstrate up to 42.7x speedup over a CPU and 2.64x over an RTX3090 GPU, as well as up to 1.45x improvement over the prior in-memory attention accelerator AttAcc.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 6 |

## 证据与限制

- taxonomy keywords: accelerator
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Taewoon Kang, Namhun Kim, Jihun Lee, Murali Annavaram, Gunjae Koo
- 发布：2026-12-02；更新：2026-12-03
- 来源：arXiv RSS；Venue：IEEE Computer Architecture Letters, vol. 25, no. 2, pp. 287-290, July-December 2026
- 代码：未发现
- 阅读深度：metadata
