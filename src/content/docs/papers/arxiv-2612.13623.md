---
title: "The Mismeasure of Toxicity: Most Published Scores Cannot Be Identified, Reproduced, or Validated"
description: "Researchers increasingly use automated toxicity scores from Perspective API, moderation endpoints, guard models, open classifiers, and LLM judges to evaluate language models and measure harmful speech."
---

**评分：45/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.13623) · [PDF](https://arxiv.org/pdf/2612.13623)

## 一句话摘要

Researchers increasingly use automated toxicity scores from Perspective API, moderation endpoints, guard models, open classifiers, and LLM judges to evaluate language models and measure harmful speech.

## 为什么值得关注

待编辑增强。

## 摘要原文

Researchers increasingly use automated toxicity scores from Perspective API, moderation endpoints, guard models, open classifiers, and LLM judges to evaluate language models and measure harmful speech. Each score depends on a tool, its version, and its configuration, yet published studies mostly present scores as a property of the text. As Perspective shuts down at the end of 2026 and researchers move to other instruments, we ask under which conditions published results can still be validated. We argue that a score must be identifiable (named at the version, checkpoint, or query date) and reproducible (obtainable again, or archived with its text) before its validity can be assessed. We test these conditions in three studies. First, a census of 8,215 papers with 21,729 instrument uses shows that only 11.3% of uses are identifiable and 6.8% also report the configuration needed to reproduce them; excluding in-house models, only 24% are identifiable. Second, rescoring 52 datasets with archived scores shows that proprietary instruments drift without having a version (Perspective's German scores fell by 0.32 since 2024) and that instruments hardly separate the constructs they claim to measure. Third, a survey of 177 authors shows that most recorded instrument versions but did not report them, only 37% can still reproduce their own measurements, 53% assume scores from the same instrument are comparable over time, and 23% knew of Perspective's shutdown. These findings inform ToxTrace, a reporting schema that links every score to its instrument, version or query date, configuration, and construct, and converts to existing evaluation metadata formats. We release 386 million scores on 17 million texts from 520 datasets in this schema. We discuss the results in light of AI evaluation validity, claims of measurement universality, and corporate power over evaluation infrastructure.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 8 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：David Hartmann, Anna Ricarda Luther, LK Seiling, Dimitri Staufer, Manuel Tonneau, Jan Batzner
- 发布：2026-12-08；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/dawiethart/mismeasure-of-toxicity](https://github.com/dawiethart/mismeasure-of-toxicity)
- 阅读深度：metadata
