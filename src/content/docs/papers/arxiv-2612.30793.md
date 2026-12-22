---
title: "Obligo: Serving Hybrid LLM Agents via Recovery Obligations"
description: "Serving multi-turn agents on hybrid language models requires both attention KV pages and a matching recurrent checkpoint to reuse a prefix."
---

**评分：38/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.30793) · [PDF](https://arxiv.org/pdf/2612.30793)

## 一句话摘要

Serving multi-turn agents on hybrid language models requires both attention KV pages and a matching recurrent checkpoint to reuse a prefix.

## 为什么值得关注

待编辑增强。

## 摘要原文

Serving multi-turn agents on hybrid language models requires both attention KV pages and a matching recurrent checkpoint to reuse a prefix. Physical cache occupancy can mislead admission control in two directions: eviction during tool waits frees pages that returning sessions will need again, while context edits can leave obsolete suffixes in memory. We present Obligo, which bases admission on each session's recovery obligation$\unicode{8212}$the pages needed to restore its retained prefix. A persistent ledger counts these pages even after eviction, while an asymmetric shield prioritizes returning turns with high prefix reuse and lets them reclaim otherwise protected pages. Obligo uses recent message ranks to predict where the next prompt will diverge; capturing a checkpoint before this boundary lets Obligo trim the suffix, reduce the obligation, and admit more sessions. On Qwen3.5 and Nemotron-H with tool waits, Obligo improves mean peak online goodput by 14-31% over FlashStates under the same admission policy. Under workload shifts, Obligo raises standard Session-SLO attainment by 11.8-29.3 percentage points over external systems and, without retuning, outperforms the best fixed concurrency limit on the same backend by 5.3 points under standard targets and 8.1 points under strict targets. On live $\tau^2$-Bench Retail tasks with rolling edits, fork capture cuts coupled recovery loss by 60% and wall time by 15% relative to tail-only checkpointing at comparable task rewards.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint, checkpointing
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Shanfeng Huang, Zhou Fang, Song Xiao, Hai Du
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
