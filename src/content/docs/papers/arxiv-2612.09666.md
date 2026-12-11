---
title: "Gradient Eligibility Is Not Learning Utility: Hidden Curricula in Vision-Language RL"
description: "Outcome-based reinforcement learning with group-relative advantages is a common approach to improving reasoning in vision-language models."
---

**评分：40/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.09666) · [PDF](https://arxiv.org/pdf/2612.09666)

## 一句话摘要

Outcome-based reinforcement learning with group-relative advantages is a common approach to improving reasoning in vision-language models.

## 为什么值得关注

待编辑增强。

## 摘要原文

Outcome-based reinforcement learning with group-relative advantages is a common approach to improving reasoning in vision-language models. In GRPO with binary correctness rewards, only mixed groups containing both correct and incorrect responses provide a relative correctness signal. Dynamic sampling keeps these groups and generates more to fill each training batch. We formalize how queries that keep producing mixed groups accumulate more updates, creating a hidden curriculum that can shift the task mixture used for updates even when the nominal data mixture stays fixed. To predict this persistence before RL, we propose response demand: the median thinking-token length from a fixed probe VLM. Demand predicts persistence beyond the target model's initial success rate. Greater persistence, however, does not guarantee greater learning gains. In matched three-seed interventions on Qwen3-VL-2B-Thinking, high-demand pools pass the filter more often and consume 1.68-2.12 times as many generated tokens as low-demand pools at the same update budget. Starting from the base checkpoint, low-demand training yields 2.17 percentage points greater held-out pass@1 gains. To make allocation an explicit choice, we propose a lightweight inverse-acceptance controller that adjusts sampling using past acceptance rates, without changing the filter. It reduces deviation from a chosen target allocation by 55-62% across three seeds at comparable generation cost. Experiments spanning Qwen and MiMo-VL families and 2B-7B targets reproduce the demand-persistence pattern. Response demand helps anticipate persistence and generation cost, while measured learning gains are needed to assess the value of any allocation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yujin Jo, Hyunjik Jo, Yireun Kim, Jinsik Lee, Taesup Kim
- 发布：2026-12-06；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
