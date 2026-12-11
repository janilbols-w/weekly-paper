---
title: "Rethinking Calibration for Vision-Language Model Weight Pruning: Source Selection, Stream Design, and Module-Specific Sensitivity"
description: "Weight pruning provides an effective means of deploying vision-language models (VLMs) under resource constraints."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.15336) · [PDF](https://arxiv.org/pdf/2612.15336)

## 一句话摘要

Weight pruning provides an effective means of deploying vision-language models (VLMs) under resource constraints.

## 为什么值得关注

待编辑增强。

## 摘要原文

Weight pruning provides an effective means of deploying vision-language models (VLMs) under resource constraints. However, existing methods typically rely on a fixed calibration dataset and a shared multimodal forward stream across heterogeneous modules, leaving the optimization potential of calibration data largely unexplored. In this work, we present the first systematic study of this overlooked design space and explore two fundamental questions: what calibration data should be used, and how should it be used across heterogeneous VLM modules? Specifically, across five VLM backbones spanning frozen and multimodally adapted language models, representative pruning families, and four evaluation benchmarks, we establish three key findings. First, task matching is an unreliable calibration-source heuristic. Input-representation proximity to the evaluation data does not predict post-pruning activation fidelity. Second, joint and factorized calibration are not interchangeable. A shared multimodal stream favors visual-token fidelity at the expense of textual representations, and the preferred stream is governed by whether the language model underwent multimodal adaptation during training. Third, factorization exposes asymmetric source requirements across modules that source diversity alone cannot explain. The vision encoder remains broadly robust across natural-image sources and visual domain shifts, whereas the language model degrades with generic web text and benefits from text that preserves visually grounded linguistic structure. Overall, our study reframes calibration from a fixed procedural step into a practical optimization dimension for VLM pruning, revealing cross-modal heterogeneity as a key to unlocking the performance potential of model compression.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Hanyun Cui, Fansen Meng, Yuan Meng, Yufeng Yao, Kangye Ji, Zhi Wang
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
