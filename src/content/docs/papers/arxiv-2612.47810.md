---
title: "Viability Is Not Enough: Performance-Bounded Residual Safety Contracts for Cooperative Autonomous Storage"
description: "Cooperative battery fleets sharing a transformer must track tariffs while honoring day-long commitments: refilling energy by midnight, delivering promised kilowatt-hours in strict windows, obeying shared feeder limits, and avoiding irreversible peak-demand spikes."
---

**评分：39/100** · AI 基础设施 > 服务平台 > 多租户、SLO 与可靠性

[论文原文](https://arxiv.org/abs/2612.47810) · [PDF](https://arxiv.org/pdf/2612.47810)

## 一句话摘要

Cooperative battery fleets sharing a transformer must track tariffs while honoring day-long commitments: refilling energy by midnight, delivering promised kilowatt-hours in strict windows, obeying shared feeder limits, and avoiding irreversible peak-demand spikes.

## 为什么值得关注

待编辑增强。

## 摘要原文

Cooperative battery fleets sharing a transformer must track tariffs while honoring day-long commitments: refilling energy by midnight, delivering promised kilowatt-hours in strict windows, obeying shared feeder limits, and avoiding irreversible peak-demand spikes. Standard runtime safety filters check only whether today's action leaves a physically valid future schedule---a viability test that ignores forced recovery cost. Across 1.26M closed-loop runs audited in exact rational arithmetic, we show that viability-only safety backfires under persistent commitments, and introduce performance-bounded residual safety contracts that jointly certify remaining feasibility and continuation cost. Four mechanisms govern closed-loop autonomy. First, asymmetric losses make energy updates concave across zero power so averaging two safe schedules can overcharge a battery; fixing sign patterns restores convexity, and widening a 1D segment to a six-vertex simplex expands mean action width by 87.1%, reversing forecast-induced policy degradation and matching full-horizon MILP within 1.09 USD/day at $4.5\times$ lower tail latency while avoiding the 78.6% stall rate of interior-point QPs. Second, worst-corner demand envelopes and linear secant majorants certify cost across local polytopes (100% chord retention at 20% slack), holding 94.5% availability within 0.11 USD/day of central MILP after 20% hardware deratings where frozen sets lose up to 99.4%. Third, shrink-before-expand escrow with peak ledgers flips -5.86 USD of blind-swap losses into +1,269 USD net savings (+3,723 USD under shocks) with zero breaches. Fourth, because scalar summaries erase charging timing ($\ge 0.65$ USD regret/order), solver-free water-filling with opportunity scoring captures 87%--101% of online-MILP service value at $22\times$--$29\times$ lower CPU while isolating a 13.8 USD/day cost gap to mid-day re-optimization.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: tail latency
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Haomin Luo, Ersha Li
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
