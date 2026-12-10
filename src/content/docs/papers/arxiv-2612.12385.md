---
title: "LoopDistill: Student-Aware Knowledge Distillation for Looped Language Models"
description: "Looped language models (LoopLMs) increase effective depth by repeatedly applying shared Transformer blocks, offering a parameter-efficient approach to reasoning."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.12385) · [PDF](https://arxiv.org/pdf/2612.12385)

## 一句话摘要

Looped language models (LoopLMs) increase effective depth by repeatedly applying shared Transformer blocks, offering a parameter-efficient approach to reasoning.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped language models (LoopLMs) increase effective depth by repeatedly applying shared Transformer blocks, offering a parameter-efficient approach to reasoning. While knowledge distillation provides a promising way for further enhancing their reasoning capabilities, conventional distillation does not explicitly account for their recurrent computation. In particular, readouts at different recurrent depths can generate reasoning trajectories with different lengths and structures. A single teacher trajectory may therefore provide uneven supervision across loops, while training only the final readout leaves intermediate loops without direct reasoning supervision. We introduce LoopDistill, a student-aware distillation framework that leverages trajectories generated at selected recurrent depths to construct depth-specific supervision targets. Each selected loop is supervised with a target adapted to its own reasoning behavior, while final-loop-anchored gradient alignment mitigates interference among depth-specific learning objectives. We evaluate LoopDistill on four mathematical reasoning benchmarks (AIME24, AIME25, AIME26, and OlympiadBench) and one code generation benchmark (LiveCodeBench v5), using Ouro-2.6B-Base as the student and Qwen3-30B-A3B or gpt-oss-20B as the teacher. Across the five benchmarks, LoopDistill achieves the highest average score with both teachers, outperforming the strongest baseline by 12.7 and 3.5 percentage points with Qwen3-30B-A3B and gpt-oss-20B, respectively.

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

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yucheng Zhang, Yuhang Zhou, Bo Peng, Yifan Wu, Zhuokai Zhao, Serena Li, Bruno Ribeiro, Lizhu Zhang, Mingyi Wang
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
