---
title: "Trace Triage: Learning to Route Recovery for Failed Agent Executions"
description: "We introduce Trace Triage, the task of predicting a recovery action for a failed LLM-based execution trace."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](https://arxiv.org/abs/2612.09291) · [PDF](https://arxiv.org/pdf/2612.09291)

## 一句话摘要

We introduce Trace Triage, the task of predicting a recovery action for a failed LLM-based execution trace.

## 为什么值得关注

待编辑增强。

## 摘要原文

We introduce Trace Triage, the task of predicting a recovery action for a failed LLM-based execution trace. Our six-action taxonomy covers local repair, retry, replan, retrieve-more, tool-fix, and escalate. We release 1,212 failed traces spanning mathematical reasoning, code generation, search-based question answering, and medical browsing, labeled through validated local repairs and human auditing of automated pre-labels. Trace content predicts recovery actions beyond the domain prior, and a lightweight TF-IDF random-forest classifier outperforms the tested few-shot LLM classifiers within distribution. Offline recovery simulation yields a modest improvement over domain-only routing and tested fixed-action policies. Human-label routing reaches 45.1%, while an empirical oracle over evaluated implementations reaches 54.9%. The evaluation assumes access to validated local edits. Replanning-related prediction errors motivate further study, but their contribution to the oracle gap is unquantified. We provide a task, dataset, and baselines for learned recovery routing.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 13 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: code generation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Akash Bonagiri, Kavin Agarwal, Fahim Islam, Gerard Janno Anderias, Daivik Bhardwaj, Gezheng Kang, Yurun Shi, Devang Borkar, Setareh Rafatirad, Houman Homayoun
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
