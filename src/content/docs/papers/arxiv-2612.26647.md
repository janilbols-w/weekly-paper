---
title: "Performance Evaluation of VibeCodeHPC with a Supervisor LLM"
description: "We investigated whether a large language model (LLM) can guide the search for faster code in VibeCodeHPC, a multi-agent system for software auto-tuning."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](https://arxiv.org/abs/2612.26647) · [PDF](https://arxiv.org/pdf/2612.26647)

## 一句话摘要

We investigated whether a large language model (LLM) can guide the search for faster code in VibeCodeHPC, a multi-agent system for software auto-tuning.

## 为什么值得关注

待编辑增强。

## 摘要原文

We investigated whether a large language model (LLM) can guide the search for faster code in VibeCodeHPC, a multi-agent system for software auto-tuning. We added a supervisor LLM to plan the search between rounds. The supervisor reviews the accepted code and measurements and proposes a comparison to test a performance hypothesis. We evaluated three code generation configurations on the Himeno benchmark, dense matrix multiplication (GEMM), and the NAS conjugate gradient benchmark (NAS-CG). For each combination, we ran three independent trials with the supervisor and three without it. Each trial had four rounds with 30 minutes per round for candidate generation, including inference. We independently remeasured the accepted version on one CPU node after each round. All 216 evaluations across 54 trials passed numerical validation and audit. Based on unrounded values, median speedup in the final round was higher with supervision in seven of nine comparisons. Two of these seven differences were small (0.34% and 0.04%). In the remaining two comparisons, both on Himeno, the median was lower with supervision. GEMM runtime fell from the first to the final round in all nine trials per condition. For NAS-CG with gpt-6.2-sol and Qwen3.8-Flash-Next-FP8 (125B), runtime fell in all six trials with supervision and four of six without it. In one NAS-CG trial, the proposed increase from 30 to 40 threads reduced the best formal time from 2.51 to 2.15 s. Subsequent tests of the same code yielded 1.68 s with 60 threads. Performance already differed before the first proposal, limiting causal interpretation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: code generation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Takahiro Katagiri, Shun-Ichiro Hayashi, Daichi Mukunoki, Tetsuya Hoshino
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
