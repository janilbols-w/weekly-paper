---
title: "From Weight Sharing to Circuit Reuse: Enabling Silent Serial Computation in Looped Transformers"
description: "Why can language models without chain of thought (CoT) solve difficult arithmetic in isolation yet stall when composing it serially?"
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.46180) · [PDF](https://arxiv.org/pdf/2612.46180)

## 一句话摘要

Why can language models without chain of thought (CoT) solve difficult arithmetic in isolation yet stall when composing it serially?

## 为什么值得关注

待编辑增强。

## 摘要原文

Why can language models without chain of thought (CoT) solve difficult arithmetic in isolation yet stall when composing it serially? Prior work attributed this reversal blocking to exact arithmetic circuits concentrating near output layers. Across 37 models and 143 operators, we decompose single-forward-pass serial computation into single execution (solving an operator alone), transfer (passing its result downstream), and re-execution (invoking the same operator repeatedly in one pass without algebraic merging). Single execution scales with size and transfer tracks residual architecture, whereas hard-arithmetic re-execution stagnates across scale and post-training. A few closed frontier models break this plateau with sharp gains in silent re-execution and multi-step depth on hard arithmetic they already master in one step. Without presuming closed-model internals, this poses a mechanistic question. Looped Transformers apply shared weights across passes, yet nearly all evaluated open-weight looped models lack arithmetic re-execution. We identify three conditions for circuit reuse: repeated access (inside the recurrent core), early activation (firing before the final pass without overwrite), and readable results (states usable by later passes). On full-loop Nanbeige4.2-3B, steering Post awakens early arithmetic yet leaves readout blocked; separately, variable-pass adaptation of Base (Base v2) plus a frozen-backbone shared linear relay (0.0047% extra parameters) lifts four-step arithmetic-lookup accuracy from 10.0% to 80.8% (vs. <= 25.0% for non-looped baselines). Controlled 0.2B pretraining from scratch further shows architectures with nearly identical language-modeling loss diverging sharply in arithmetic re-execution and extrapolation, shifting the structural boundary of CoT monitorability.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: weight sharing
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Boxuan Jiang, Lingyu Li, Yan Teng, Xia Hu
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
