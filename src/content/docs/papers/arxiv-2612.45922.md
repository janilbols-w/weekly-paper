---
title: "PREVENT: Preventing Premature Handoff in Service Agents"
description: "Large language model (LLM) agents increasingly handle customer service requests, but they often hand off to a human without checking whether the user's request (plan A) can be revised to plan B, a possible alternative that the agent may discover by asking the user or checking records, to be resolved without human intervention."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.45922) · [PDF](https://arxiv.org/pdf/2612.45922)

## 一句话摘要

Large language model (LLM) agents increasingly handle customer service requests, but they often hand off to a human without checking whether the user's request (plan A) can be revised to plan B, a possible alternative that the agent may discover by asking the user or checking records, to be resolved without human intervention.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model (LLM) agents increasingly handle customer service requests, but they often hand off to a human without checking whether the user's request (plan A) can be revised to plan B, a possible alternative that the agent may discover by asking the user or checking records, to be resolved without human intervention. Existing benchmarks by requiring users to volunteer information that reveals Plan B, whether agents can avoid handoffs by discovering plan B is not evaluated. In about one third of the airline and retail tasks in $\tau^2$-bench, premature handoffs cannot be evaluated. PREVENT-Bench repurposes $\tau^2$-bench to require agents to obtain necessary information for plan B. Under this evaluation, the resolved requests of Qwen3.5-9B fall from 84% on $\tau^2$-bench to 22%. In addition, our proposed evaluation can also be a training objective, successful trajectories are scarce, and dialogue-level rewards do not identify the turn responsible for premature handoffs. We therefore propose PREVENT-Hint, which branches failed dialogues at the premature decision turn with a hint to gather information first, and learns from the reward difference and hint-guided self-distillation. PREVENT-Hint improves avg pass^k from 0.8 to 41.8, compared with 27.2 for GRPO, while reducing premature handoffs and preserving performance on the original $\tau^2$-bench. It also achieves higher scores than the baselines on two out-of-domain benchmarks.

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

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Minseong Hwang, Soyoung Yoon, Donghyun Kim, Seung-won Hwang
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
