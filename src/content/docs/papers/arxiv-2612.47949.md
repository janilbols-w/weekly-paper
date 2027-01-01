---
title: "SketchFactory: A Unified Framework for Learning and Evaluating Sketch-to-Code Generation"
description: "Generating runnable front-end code from hand-drawn sketches and textual requirements can accelerate interface development."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](https://arxiv.org/abs/2612.47949) · [PDF](https://arxiv.org/pdf/2612.47949)

## 一句话摘要

Generating runnable front-end code from hand-drawn sketches and textual requirements can accelerate interface development.

## 为什么值得关注

待编辑增强。

## 摘要原文

Generating runnable front-end code from hand-drawn sketches and textual requirements can accelerate interface development. Existing work on sketch-to-code has primarily focused on benchmark development. However, a unified framework integrating training data synthesis, task-specific evaluation, and reinforcement learning algorithm remains lacking. To address this gap, we introduce SketchFactory, a pipeline that synthesizes high-quality sketch-to-code data by deriving sketches and textual requirements from rendered webpages. We further propose an evaluation strategy that uses a vision-language model to judge rendered pages along interpretable quality dimensions, accommodating geometric imprecision in sketches. Building on these multidimensional scores, we develop difficulty-adaptive reward reweighting DARR, a reinforcement learning algorithm that shifts reward weights toward the policy's weaker dimensions based on recent dimension-wise performance. Experiments on two benchmarks under two independent judges show that trained on SketchFactory data with DARR, our DARR-Qwen3-8B policy raises the overall score of its base model by $1.42$--$5.05$ points on a $0$--$10$ scale across the four benchmark--judge settings.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: code generation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Biao Liu, Qian-Wen Zhang, Guotao Liang, Yinghui Li, Di Yin, Xing Sun, Xin Geng, Ning Xu
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
