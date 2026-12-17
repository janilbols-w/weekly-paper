---
title: "Feeding Draft Models Richer Target Features: Sparse Feature Fusion and Slot Mixing for Speculative Decoding"
description: "Block-parallel speculative decoding accelerates large language model inference by drafting multiple tokens in one forward pass and verifying them in parallel, while preserving the target model's output distribution."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.23699) · [PDF](https://arxiv.org/pdf/2612.23699)

## 一句话摘要

Block-parallel speculative decoding accelerates large language model inference by drafting multiple tokens in one forward pass and verifying them in parallel, while preserving the target model's output distribution.

## 为什么值得关注

待编辑增强。

## 摘要原文

Block-parallel speculative decoding accelerates large language model inference by drafting multiple tokens in one forward pass and verifying them in parallel, while preserving the target model's output distribution. Despite the computational benefits of eliminating sequential drafting, the resulting one-pass design creates two structural challenges: the drafter must gather rich target context at once without excessive capture and aggregation overhead, and differentiate all mask slots without iterative feedback. In response, we present DFusion, a plug-and-play architecture that co-designs training and serving to address both bottlenecks. SSM (Sparsity-driven Source Mixing) enriches target-feature conditioning and learns sparse source mixtures, which are accumulated directly in the target forward pass to reduce serving overhead. SlotMix introduces signed per-channel slot operators at residual boundaries, enabling efficient differentiation of draft slots. In addition, DFusion can be smoothly integrated into mainstream block-parallel drafter architectures, including DFLASH2, DSpark, and Domino, in a plug-and-play manner. Through a prototype implementation on SGLang and comprehensive experiments with Qwen3-4B on six benchmarks, DFusion improves acceptance length by up to 5.9% and output TPS by up to 13.8% compared with state-of-the-art block-parallel drafters.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Rui Guo, Xiandong Zhao, Tiantian Han, Lu Tian
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
