---
title: "Answer-Conditioned Chains of Thought Degrade Verifiable-Reasoning Distillation in Large Language Models"
description: "A standard recipe for distilling reasoning into large language models is to sample chains of thought from a generator, keep those that reach the correct answer, and fine-tune a student on the survivors."
---

**评分：46/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2607.14552) · [PDF](https://arxiv.org/pdf/2607.14552)

## 一句话摘要

A standard recipe for distilling reasoning into large language models is to sample chains of thought from a generator, keep those that reach the correct answer, and fine-tune a student on the survivors.

## 为什么值得关注

待编辑增强。

## 摘要原文

A standard recipe for distilling reasoning into large language models is to sample chains of thought from a generator, keep those that reach the correct answer, and fine-tune a student on the survivors. When sampling fails to produce a correct chain, or when available chains look noisy, a popular fix shows the generator the gold answer and asks for a chain reaching it. We show that such a chain teaches the wrong behavior despite reaching the right answer, and the correctness filter cannot catch this, because the chain is correct by construction. With generator, problems, filter, and recipe fixed, training a strong reasoning model on its own answer-conditioned chains leaves it 16.2 points weaker on MATH-500 than training on the answer-blind corpus from the same problems. The gap grows with difficulty, to 27.2 points on AIME problems. The chains rationalize backward from the shown answer instead of deriving it, shift toward stating it early, and pass the habit to the student. Excising the restated answer removes most of a conditioned chain's harm yet leaves answer-first chains from answer-blind generations untouched, a repair needing no provenance labels. The effect replicates in code, where kept chains pass their tests. Multiple-choice benchmarks show no penalty, confining the damage to verifiable reasoning. This early-answer shift, measured on generations before any fine-tuning, orders the penalty across eight models from four families. Our results show that generating answer-blind costs nothing extra and avoids the damage. Code is available at https://github.com/js-lee-AI/answer-leakage.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Jungseob Lee, Seungyoon Lee, Dongyub Jude Lee, Suhyune Son, Sungbin Han, Sugyeong Eo, Heuiseok Lim
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/js-lee-AI/answer-leakage](https://github.com/js-lee-AI/answer-leakage)
- 阅读深度：metadata
