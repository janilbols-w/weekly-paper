---
title: "Beyond Code Generation: Evaluating LLM Agents' Software Engineering Capabilities via Board Game Digitization"
description: "Evaluating whether LLM coding agents can build complete, stateful software systems from dense written specifications remains a critical challenge in software engineering."
---

**评分：42/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](https://arxiv.org/abs/2612.34655) · [PDF](https://arxiv.org/pdf/2612.34655)

## 一句话摘要

Evaluating whether LLM coding agents can build complete, stateful software systems from dense written specifications remains a critical challenge in software engineering.

## 为什么值得关注

待编辑增强。

## 摘要原文

Evaluating whether LLM coding agents can build complete, stateful software systems from dense written specifications remains a critical challenge in software engineering. Existing coding benchmarks primarily focus on short-program synthesis or repository repair, leaving open how faithfully agents implement interdependent rules that only interact over long execution histories. Systematically testing such interactions is also difficult because untargeted execution rarely reaches deep, rule-specific states. To address these challenges, our key idea is to use board game digitization with a non-visual interface to isolate executable rule logic and verify implementations via deterministic differential replay over rule-targeted histories. To this end, we introduce BG-100, a benchmark requiring coding agents to turn the written rules of 100 board games into non-visual Python engines, alongside BG-DIVER, a rule-directed test generator that uses an LLM to guide gameplay toward specific rule preconditions and construct replayable test vectors. By replaying identical action sequences on submitted and verified reference engines, this framework enables reproducible, fine-grained verification of multi-turn rule interactions, quantified by Rule Fidelity, while reaching deep game states that untargeted exploration fails to cover. Across five random seeds, BG-DIVER covers 88.2% of rule requirements on average, compared to 49.6% for untargeted exploration. Evaluating five models on 9,624 hidden tests, GPT-6.1 Sol achieves the highest mean Rule Fidelity (31.45/100) and a 16.0% full-suite pass rate, with interface violations being the most common first failure for every model.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 4 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: code generation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Peisong Wang, Aochuan Chen, Fangwen Mu, Zhitao Wang, Zinan Zheng, Heng Chang, Jun Zhou, Long Wang, Jia Li
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
