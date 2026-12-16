---
title: "Dust: Small Open Models That Write 3D Assets as Code"
description: "Frontier language models write programs that build 3D assets."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > MoE 路由与专家优化

[论文原文](https://arxiv.org/abs/2612.20963) · [PDF](https://arxiv.org/pdf/2612.20963)

## 一句话摘要

Frontier language models write programs that build 3D assets.

## 为什么值得关注

待编辑增强。

## 摘要原文

Frontier language models write programs that build 3D assets. Small open models rarely do, and we argue that what they lack is structured training data. We propose a three-part recipe, starting with Sand3D: a compact Python language for 3D modeling, in which we write, with one structure, a corpus of more than 110,000 industrial, hard-surface and organic assets that we release. A model is fine-tuned on this corpus, then trained by reinforcement learning with a reward that checks validity, connectivity and absolute scale on top of appearance and geometry. The resulting models, Dust, have 2B to 9B parameters and write each program in a single attempt. On three 3D generation benchmarks, the 9B model is ahead of every open model we evaluate in rigid F1, up to a mixture of experts of 2.8T parameters, and on 3DCodeBench our models are statistically indistinguishable in shape from two of the frontier models we evaluate. On 3DCodeBench, fine-tuning takes the base models from almost no valid program to valid programs on two thirds of the tasks, and reinforcement learning then makes nearly all programs build and improves their shapes. Controlled studies at equal assets show that the language matters: Blender Python programs are a median 2.8 times as long as their Sand3D programs, and on articulated assets, training in Sand3D nearly doubles the build rate of the SDK they were written in.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: mixture of experts
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Thibault Neveu, Andrea Loy, Lucy Paureau, Ma\"elys Jusseaux, Glenn Avezoux, Fadwa Qorchi, July Rabot
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
