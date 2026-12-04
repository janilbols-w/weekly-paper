---
title: "VP-OBS: Visual Token Pruning with Multi-Objective Optimal Brain Surgeon"
description: "Visual token pruning reduces the prefill computation and KV-cache cost of multimodal language models, but selecting a compact subset alone does not account for changes in visual coverage and attention aggregation."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.03959) · [PDF](https://arxiv.org/pdf/2612.03959)

## 一句话摘要

Visual token pruning reduces the prefill computation and KV-cache cost of multimodal language models, but selecting a compact subset alone does not account for changes in visual coverage and attention aggregation.

## 为什么值得关注

待编辑增强。

## 摘要原文

Visual token pruning reduces the prefill computation and KV-cache cost of multimodal language models, but selecting a compact subset alone does not account for changes in visual coverage and attention aggregation. We propose VP-OBS, which models visual token pruning as coupled selection and compensation through its structural correspondence with the deletion--compensation principle of Optimal Brain Surgeon (OBS). A shared reconstruction objective captures visual coverage, attention normalization, and the fixed-reference output response. For selection, conditional kernel coverage iteratively favors information not yet represented by the retained tokens and reduces the influence of dense, redundant visual directions. For compensation, a bound-constrained quadratic program computes positive reweighting coefficients that adjust attention contributions while preserving the original retained embeddings. We evaluate VP-OBS across model families, model sizes, and visual-token retention rates, with task comparisons and targeted analyses of selection and compensation. On Qwen3-VL-30B-A3B, VP-OBS achieves 84.36% TextVQA accuracy at 50% visual-token retention, compared with 84.72% for the dense model, and 88.01% POPE F1 at 25% retention, compared with 88.60% for the dense model. These results highlight the value of coupling token selection and compensation through a shared reconstruction objective for retaining useful visual information under limited token budgets.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Shiwen Wang, Pengxiang Zhao, Xing Li, Xianzhi Yu, Yaoyuan Wang, Xiaoming Yuan
- 发布：2026-12-02；更新：2026-12-03
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
