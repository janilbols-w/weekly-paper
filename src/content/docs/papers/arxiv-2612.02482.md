---
title: "RBioBench: an execution-based benchmark for biomedical R code generation"
description: "Language models and coding agents increasingly generate R code for biomedical analyses, but reliable results require more than code that runs."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](https://arxiv.org/abs/2612.02482) · [PDF](https://arxiv.org/pdf/2612.02482)

## 一句话摘要

Language models and coding agents increasingly generate R code for biomedical analyses, but reliable results require more than code that runs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Language models and coding agents increasingly generate R code for biomedical analyses, but reliable results require more than code that runs. Existing benchmarks rarely compare outputs with reference results or distinguish execution failures from silent errors that produce plausible but incorrect results. We introduce RBioBench, a benchmark of 296 Bioconductor and Pharmaverse tasks with hidden reference outputs and diagnostic tools that separate interface errors, which prevent code from running, from silent errors. Evaluated directly across all tasks, the best-performing model passes 55.4%; most clinical-task crashes stem from nonexistent functions or arguments. Agents that execute and revise code achieve pass rates of up to 82.4%, primarily by correcting interface errors, yet 25% of their error-free runs still generate incorrect outputs. These findings suggest that execution feedback helps agents learn how to use scientific software more than what analyses to perform. RBioBench offers a benchmark and a verifier for self-correcting scientific agents.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: code generation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Xihao Piao, Dong Wang, Ziwei Yang, Zhenyu He, Zhao Tian, Yilong Zhang, Erick Scott, Jiacheng Lin, Lingwei Zhu, Junjie Chen, Zheng Chen, Jimeng Sun
- 发布：2026-12-03；更新：2026-12-03
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
