---
title: "2DSD: Two-Dimensional Speculative Decoding for Looped Language Models"
description: "Looped language models (LMs) increase effective depth without increasing parameter count, but decoding latency and KV cache memory scale linearly with the number of loops."
---

**评分：47/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.35772) · [PDF](https://arxiv.org/pdf/2612.35772)

## 一句话摘要

Looped language models (LMs) increase effective depth without increasing parameter count, but decoding latency and KV cache memory scale linearly with the number of loops.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped language models (LMs) increase effective depth without increasing parameter count, but decoding latency and KV cache memory scale linearly with the number of loops. Speculative Decoding (SD) drafts tokens cheaply along the token dimension and verifies them in parallel using the target LM. Looped LMs, however, expose two axes of speculation, tokens and depth. We exploit this fact and propose 2DSD, a two-dimensional SD method designed for looped LMs. It combines block drafting at early-loop readouts with overlapping loop execution while preserving the model's greedy outputs and sampling distribution. To further improve throughput, we integrate last-loop KV cache sharing to reduce KV cache read traffic, applying lightweight self-distillation where needed to maintain model quality. Across different looped LMs, 2DSD achieves geometric mean throughput speedups of up to 7.6x for greedy decoding and 5.5x for sampling over native AR. 2DSD sustains speculation gains at long context and across hardware platforms, and reduces KV cache storage while preserving model quality. Overall, 2DSD solves two critical issues in looped LMs (KV cache memory and low throughput) and makes effective-depth scaling at a fixed parameter count practical for inference.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 16 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Minseo Kim, Arnav Chavan, Minhyuk Seo, Yuezhou Hu, Minjae Lee, Wonjun Kang, Michael W. Mahoney, Kurt Keutzer, Coleman Hooper, Amir Gholami
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
