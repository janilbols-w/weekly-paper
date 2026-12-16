---
title: "WETAP: Width-Entropy-Aware Token Tree with Probability-Depth Pruning for LLM Speculative Decoding"
description: "Speculative decoding (SD) accelerates LLM inference by using a draft model to generate candidate tokens and a target model to verify them in parallel."
---

**评分：46/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.21876) · [PDF](https://arxiv.org/pdf/2612.21876)

## 一句话摘要

Speculative decoding (SD) accelerates LLM inference by using a draft model to generate candidate tokens and a target model to verify them in parallel.

## 为什么值得关注

待编辑增强。

## 摘要原文

Speculative decoding (SD) accelerates LLM inference by using a draft model to generate candidate tokens and a target model to verify them in parallel. Tree-based SD methods further expand candidate sequences into a token tree to increase accepted tokens per verification. We find that the desired expansion width varies with layer-wise uncertainty, adjacent-layer entropy exhibits strong persistence, and deeper tokens can retain acceptance potential even as cumulative draft probability decreases with depth. These findings are not jointly captured by the fixed-width construction and probability-only pruning commonly used in existing methods. Motivated by these findings, we propose WETAP, a training-free framework for adaptive tree construction and pruning. WETAP uses previous-layer entropy to determine the next-layer width and a probability-depth joint score to retain potentially acceptable deep tokens during pruning. Across model families and tasks, WETAP consistently outperforms strong tree-based baselines, achieving up to 2.5x and 4.8x speedup on 8B and 70B LLaMA target models, respectively. Integrating WETAP with EAGLE-3 also yields consistent gains, demonstrating compatibility with an EAGLE-style drafter.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: draft model, speculative decoding
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Leiquan Zheng, Yuan Liu
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
