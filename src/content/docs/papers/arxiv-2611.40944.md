---
title: "Acceptance Rules in Local-First Prompt-Evolution Loops: Permutation Floors, Record Anchors, and Noise Margins"
description: "When may a self-improvement loop accept a candidate?"
---

**评分：42/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2611.40944) · [PDF](https://arxiv.org/pdf/2611.40944)

## 一句话摘要

When may a self-improvement loop accept a candidate?

## 为什么值得关注

待编辑增强。

## 摘要原文

When may a self-improvement loop accept a candidate? We develop an acceptance-rule theory for verifier-gated loops -- power floors, anchor bounds, noise margins, fault tolerance of the paired permutation gate -- and instantiate it in LDV-RSI on consumer Apple Silicon: an 8B proposer mutates a compaction prompt, a 4B model executes it, and the keep/rollback gate is a frozen deterministic verifier behind a paired sign-flip permutation test. In a pre-registered 30-run expansion on an M5 Max, runs with at least 2 accepted candidates improved 2.5-3.1x over the baseline (0.650 to 1.6-2.0 on a 2.0 ceiling, zero cloud calls); kept improvements cost ~21 minutes each, gate tokens zero; the v1 keep-count effect attenuates 3x at N=30. Four negative results are load-bearing: (1) pooled gates are conservative on heterogeneous task sets; (2) an all-fixture-wins gate starves on real transcripts (10/10 dominating candidates refused); (3) memory summaries alone add no demonstrated value over verbatim failure evidence; (4) a 32B local LLM judge kept 13/26 grader-hack decoys and never picked the genuine improvement (0/6), the deterministic gate 0/26 -- selection signals must not share a loss surface with what they grade. We prove a permutation p-floor (p >= 2/2^n) explaining every observed starvation; an incumbent anchor bounds one acceptance, a record anchor bounds whole-run loss below the best deployed state; the margin-above-noise condition keeps sampling luck out; and symmetrically recorded scorer faults starve but never invert the gate, candidate-side faults breaking it. Two pre-registered forward tests refute its keep-fraction predictions: keep fraction is non-monotone over a difficulty gradient, and with headroom inverted by construction it stays within baseline noise. We release the loop kernel as a pure-stdlib library with a budget accounting under unified memory.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: unified memory
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Xihai Wang, Weibu Kong
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
