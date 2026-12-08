---
title: "SKS: Speculative Kernel Search with Budget-Aware Backup Valuation"
description: "LLM-driven GPU kernel optimization must explore interacting transformations under a finite budget."
---

**评分：40/100** · LLM 高效推理 > Runtime 与内存效率 > Kernel 与算子融合

[论文原文](https://arxiv.org/abs/2612.07459) · [PDF](https://arxiv.org/pdf/2612.07459)

## 一句话摘要

LLM-driven GPU kernel optimization must explore interacting transformations under a finite budget.

## 为什么值得关注

待编辑增强。

## 摘要原文

LLM-driven GPU kernel optimization must explore interacting transformations under a finite budget. Individual edits provide intermediate feedback, but strictly improving search may miss joint benefits. Composite edits explore these interactions directly, yet failed proposals may discard useful partial implementations. We propose Speculative Kernel Search (SKS), which combines fine-grained optimization with composite exploration and executable backup preservation. From a single generation response, SKS constructs a primary implementation (Main) and at most one independently testable Backup from generator-designated core edits. Its budget-aware scoring combines immediate utility with the Backup's incremental continuation value, taking into account the chance that Main misses its target and the remaining budget. We derive a Backup's incremental value in the final slot and identify when the proposal score captures it. On 59 KernelBench tasks with at most 20 slots each, SKS achieves a $2.196\times$ geometric mean speedup over PyTorch eager and reaches at least $1.05\times$ on 37 tasks. SKS outperforms six baselines on both metrics. Of 133 tested backups, 11 improve the incumbent, and four tasks first reach the target through a backup. In decision replay, continuation-aware scoring changes proposal rankings.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu kernel, kernel optimization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yifan Wu, Yufeng Zhang, Kenli Li
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
