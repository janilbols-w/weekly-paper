---
title: "TASC: Sparse Attention for Video Diffusion with User-Specified Speedup Targets"
description: "Diffusion Transformers (DiTs) enable high-quality video generation but incur substantial computational costs due to quadratic spatiotemporal attention, particularly at high resolutions and long video durations."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.09221) · [PDF](https://arxiv.org/pdf/2612.09221)

## 一句话摘要

Diffusion Transformers (DiTs) enable high-quality video generation but incur substantial computational costs due to quadratic spatiotemporal attention, particularly at high resolutions and long video durations.

## 为什么值得关注

待编辑增强。

## 摘要原文

Diffusion Transformers (DiTs) enable high-quality video generation but incur substantial computational costs due to quadratic spatiotemporal attention, particularly at high resolutions and long video durations. Existing sparse attention methods reduce these costs by selectively computing important attention interactions, but their sparsity parameters do not directly translate into predictable runtime speedups, and their budgeting policies may overlook substantial differences in attention characteristics across model components. We present TASC, a speedup-guided adaptive attention budgeting framework that translates user-specified speedup targets into attention computation budgets using a calibrated runtime model and dynamically adjusts sparsity through online calibration. TASC further exploits variations in attention concentration to distribute computation across groups of similar query tokens, allocating larger budgets to those with more concentrated attention distributions. Evaluations across Wan2.1, Wan2.2, and HunyuanVideo on text-to-video and image-to-video generation demonstrate that TASC consistently improves generation fidelity over existing sparse attention methods while requiring fewer exact attention computations, achieving up to 74.4$\times$ attention computation reduction. Across multiple models and resolutions, TASC achieves a mean absolute deviation of only 1.48% from requested speedups and delivers up to 41$\times$ per-iteration speedup over dense attention for 4K video generation. The code will be released upon acceptance.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: sparsity
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Hossein Entezari Zarch, Lingyi Liu, Binh Tang, Baolin Li, Shaojing Li, Murali Annavaram
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
