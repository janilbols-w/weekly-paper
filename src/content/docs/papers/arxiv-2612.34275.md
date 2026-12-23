---
title: "Paradigm Bias in Code Generation: Diagnosing and Mitigating the Iterative-Recursive Asymmetry in LLMs with LRLBench"
description: "Most non-trivial programming tasks admit multiple solution paradigms, such as recursion and iteration, yet whether LLMs command them equally is largely uncharacterized; we study iteration versus recursion, where the CS education literature establishes recursion as the harder paradigm for humans."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](https://arxiv.org/abs/2612.34275) · [PDF](https://arxiv.org/pdf/2612.34275)

## 一句话摘要

Most non-trivial programming tasks admit multiple solution paradigms, such as recursion and iteration, yet whether LLMs command them equally is largely uncharacterized; we study iteration versus recursion, where the CS education literature establishes recursion as the harder paradigm for humans.

## 为什么值得关注

待编辑增强。

## 摘要原文

Most non-trivial programming tasks admit multiple solution paradigms, such as recursion and iteration, yet whether LLMs command them equally is largely uncharacterized; we study iteration versus recursion, where the CS education literature establishes recursion as the harder paradigm for humans. A model that silently favors one paradigm ignores refactoring requests and violates codebase conventions. Existing benchmarks score pass@k without constraining the generated paradigm, leaving any asymmetry invisible. We introduce LRLBench, containing 3,000 competitive-programming problems each paired with an execution-verified iterative and recursive reference solution. We separate program comprehension (output tracing) from production (paradigm-conditioned generation). Across three open-weight models from 4B to 31B, tracing accuracy agrees within 3pp, but during code generation pass@1 on a 1,000 problem held-out split trails by 6.9-10.1pp under recursion, including for GLM 5.1 (generation). Therefore, we identify a comprehension-production dissociation in LLMs. We use abstract syntax tree (AST) checks on two models' outputs and find about 29% full adherence to recursion versus 86-93% to iteration. On Fine-tuning Qwen3-4B-Instruct with GRPO on paradigm-conditioned correctness rewards, a recursion-specialized run recovers +4.6pp recursive pass@1 at a 1.1pp iterative cost (deficit 9.9$\rightarrow$4.2pp), while a matched iteration run produces no measurable change (+0.3pp).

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

- taxonomy keywords: code generation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ishaan Bansal, Atharv Gupta, Pratham Singla, Shivank Garg, Vihan Singh
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
