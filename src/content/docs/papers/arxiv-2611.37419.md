---
title: "Generic, Not Wrong: Behavioural Drift under Visual KV-Cache Pruning"
description: "Visual tokens dominate the KV cache of Video-LLMs, making their pruning a common efficiency strategy whose validity is typically established by showing that task accuracy is preserved."
---

**评分：40/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2611.37419) · [PDF](https://arxiv.org/pdf/2611.37419)

## 一句话摘要

Visual tokens dominate the KV cache of Video-LLMs, making their pruning a common efficiency strategy whose validity is typically established by showing that task accuracy is preserved.

## 为什么值得关注

待编辑增强。

## 摘要原文

Visual tokens dominate the KV cache of Video-LLMs, making their pruning a common efficiency strategy whose validity is typically established by showing that task accuracy is preserved. A flat accuracy curve does not imply preserved behaviour: across twelve pruning configurations on NExT-QA, up to 27% of predictions change while accuracy moves only marginally. Accuracy also fails to separate uniform-random selection from attention-based criteria, whereas a paired, label-free divergence measure against the model's own full-cache generation separates them with a clear margin. On MSR-VTT captioning, pruned captions become far less able to identify which video they describe (R@1 33.0% to 15.4%) and more generic in vocabulary, and truncating full-cache captions to the same length does not reproduce this loss. The reference-based metrics we report show no consistent degradation, tracking caption length instead of content. We recommend that pruning evaluations report a uniform-random control alongside any attention-based criterion, together with at least one paired, length-robust behavioural measure.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache, kv-cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Md Salman Shamil, Md Adnan Arefeen
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
