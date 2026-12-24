---
title: "Removing Shortcuts Is Not Enough: Auditing Graph Reasoning"
description: "Reasoning benchmark accuracy can overstate intended ability when simpler rules recover the labels."
---

**评分：41/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.36721) · [PDF](https://arxiv.org/pdf/2612.36721)

## 一句话摘要

Reasoning benchmark accuracy can overstate intended ability when simpler rules recover the labels.

## 为什么值得关注

待编辑增强。

## 摘要原文

Reasoning benchmark accuracy can overstate intended ability when simpler rules recover the labels. We audit synthetic Controlled Chain-Following (CCF) tasks for task validity, held-out acquisition, and controlled extrapolation, and separately test label sufficiency on an exploratory slice of a published graph benchmark. In original CCF, the target is the only entity occurring once; a parameter-free counting rule reaches 100% without following edges, and distractor probes that break this cue drop checkpoint accuracy to 21-50%. A controlled two-hop task that rules out count-only solutions is acquired in all five seeds by both learned-absolute and rotary encodings. On a larger task, auxiliary edge supervision raises acquisition passes from 2/5 to 5/5 (learned) and 4/5 to 5/5 (RoPE), yet accuracy still falls from near 100% at query distance 2 to 24-32% at distances 3-4 with graph size and positions fixed; a post-hoc reuse of the matched-ablation checkpoints finds no reliable extrapolation benefit from the auxiliary loss there, and doubling encoder depth helps learned positions but hurts RoPE sharply. On the connected NLGraph cycle-detection slice, node and edge counts recover all 191 test labels - a valid algorithm, not an annotation artifact - and a four-fold token-budget increase removes most LLM output truncation but still leaves step-by-step accuracy near the constant-answer baseline. The same two LLMs also show strong prompt sensitivity on CCF (82-96% step-by-step vs. 1-25% direct at distance 4). These findings underscore the need to distinguish task validity, acquisition, extrapolation, and evaluation protocol when interpreting benchmark scores.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 13 |
| practical impact | 5 |
| reproducibility | 3 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Farizeh Aldabbas, Hossam Elsafty, Rafet Sifa
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
