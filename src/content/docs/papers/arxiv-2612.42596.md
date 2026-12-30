---
title: "SUPACODER: A Biren GPU Kernel Agent with Execution-Feedback Reinforcement Learning"
description: "Large language models have achieved remarkable progress in CUDA and Triton GPU kernel generation."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > Kernel 与算子融合

[论文原文](https://arxiv.org/abs/2612.42596) · [PDF](https://arxiv.org/pdf/2612.42596)

## 一句话摘要

Large language models have achieved remarkable progress in CUDA and Triton GPU kernel generation.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models have achieved remarkable progress in CUDA and Triton GPU kernel generation. Extending this capability to specialized programming environments requires backend-specific training data and execution validation. We present SUPACODER, a GPU kernel generation agent trained with hardware execution feedback for the T-Mode programming model of BIRENSUPA. To facilitate model training and evaluation, we build a dataset of 4000 standardized T-Mode kernel tasks derived from production-grade Biren GPU acceleration libraries. Each task includes an independent reference implementation, a compilation and execution evaluator, and mutation tests to validate the evaluator's ability to filter invalid implementations. Built upon the Qwen3.8-27B model, we first apply supervised fine-tuning to teach the model the SUPA programming paradigm, followed by execution-feedback reinforcement learning using Group Relative Policy Optimization to yield SUPACODER. Evaluated on 160 test tasks, SUPACODER increases the compilation pass rate from 20.63% to 74.38% and the correctness rate from 5.00% to 46.25% relative to the base model.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu kernel, kernel generation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yuanqing Liu, Liucheng Duan
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
