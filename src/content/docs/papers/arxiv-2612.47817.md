---
title: "CREST: Self-Evolving LLMs via Reference-Solution-Free Optimization Environments"
description: "A central challenge in recursive self-improvement (RSI) is providing reliable feedback when language models generate their own training problems."
---

**评分：47/100** · LLM 高效推理 > Runtime 与内存效率 > Kernel 与算子融合

[论文原文](https://arxiv.org/abs/2612.47817) · [PDF](https://arxiv.org/pdf/2612.47817)

## 一句话摘要

A central challenge in recursive self-improvement (RSI) is providing reliable feedback when language models generate their own training problems.

## 为什么值得关注

待编辑增强。

## 摘要原文

A central challenge in recursive self-improvement (RSI) is providing reliable feedback when language models generate their own training problems. When verification requires an answer key, a model is limited to problems it already knows how to solve. We introduce CREST (Continuous Reference-free Environment Self-Training), a self-training framework built on self-generated, continuously scored optimization environments requiring no stronger teacher, reference solutions, or external document corpus. The key insight is that a model can specify how to measure an improvement before it can demonstrate one. A proposer writes each problem, a feasible baseline, and an executable verifier that checks constraints and scores candidate solutions. In our first instantiation, CREST-Frozen, the proposer stays fixed while the solver learns through reinforcement learning (RL) to beat these baselines, promoting its own discoveries into progressively harder targets. Empirically, CREST-Frozen improves Qwen3-8B across external optimization and coding benchmarks, lifting AlgoTune speedups past Qwen3-Coder-30B-A3B-Instruct, more than tripling valid CUDA kernel generation on KernelBench-40, and transferring to discrete pass/fail coding on APPS and LiveCodeBench (+7.4 percentage points), whereas RL on human-authored APPS problems degrades every other benchmark we tested below the base model. Controlled ablations further show that dropping reference solutions yields 2.8x as many active training tasks, and that crediting only strict improvements over the baseline prevents the degradation seen under unthresholded group-relative rewards on hidden optimization tasks. CREST therefore offers a practical, teacher-free and reference-free path toward scaling self-training without external training corpora.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 7 |
| rigor | 11 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: cuda kernel, kernel generation
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Kevin Phuong
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
