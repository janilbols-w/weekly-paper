---
title: "TESS: Template-Enhanced Speculative Sampling for High-Performance LLM Inference"
description: "The autoregressive decoding process of large language models leads to high costs and slow inference speeds."
---

**评分：46/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.14213) · [PDF](https://arxiv.org/pdf/2612.14213)

## 一句话摘要

The autoregressive decoding process of large language models leads to high costs and slow inference speeds.

## 为什么值得关注

待编辑增强。

## 摘要原文

The autoregressive decoding process of large language models leads to high costs and slow inference speeds. Speculative sampling is a common way to speed up these models, but many current methods require training a separate draft model and using extra GPU memory. These requirements make it hard to quickly deploy models in many specific industries. In this paper, we propose TESS (Template-Enhanced Speculative Sampling), an approach that speeds up inference without any extra training or memory overhead. We observed that in many fields, such as finance and medicine, a large portion of the output is fixed and follows a specific template. TESS uses these fixed sections as draft tokens and verifies them in a single forward pass with the target model. Additionally, its matching-based design naturally provides users with the flexibility to define custom suggested tokens, extending acceleration to partially predictable outputs. We implemented TESS within the vLLM engine to provide a simple solution that works alongside existing tools. Experiments on Llama-3.1, DeepSeek R1, and Qwen3 show that TESS achieves a speedup of 1.1x to 4.6x. The acceleration improves as the template contains more fixed content. On general benchmarks like SOB, TESS provides a basic speed increase of about 50\%. In cases with a low ratio of fixed content, TESS is not as fast as EAGLE-3, but it still maintains a close level of performance. However, as the number of fixed fields increases, TESS significantly outperforms EAGLE-3. This makes our approach a low-cost and useful tool for improving model speed in production environments.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yong Wu, GuoZhi Zhao, TengTeng Zhang
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
