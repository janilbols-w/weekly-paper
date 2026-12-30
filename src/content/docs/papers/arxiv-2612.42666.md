---
title: "RICA: Retrospectively Informed Credit Attribution for Agentic Reinforcement Learning"
description: "Agentic reinforcement learning (RL) trains language models through multi-turn interactions, yet sparse trajectory-level rewards offer little guidance on which decisions contributed to the outcome."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.42666) · [PDF](https://arxiv.org/pdf/2612.42666)

## 一句话摘要

Agentic reinforcement learning (RL) trains language models through multi-turn interactions, yet sparse trajectory-level rewards offer little guidance on which decisions contributed to the outcome.

## 为什么值得关注

待编辑增强。

## 摘要原文

Agentic reinforcement learning (RL) trains language models through multi-turn interactions, yet sparse trajectory-level rewards offer little guidance on which decisions contributed to the outcome. On-policy self-distillation (OPSD) provides denser feedback by rescoring student actions under privileged context such as task skills. However, teacher preference alone does not establish whether an action advanced the task. We propose Retrospectively Informed Credit Attribution (RICA), which learns from past outcomes when to trust local teacher-student signals and uses them to assign credit across turns and tokens. RetroBank fits a compact sequence model to recent successful and failed trajectories. Given a completed trajectory and its outcome, forward-backward smoothing estimates turn-level credit. CreditLens then measures each decision token's influence on that same credit estimate through exact local posterior reweighting. The resulting weights scale policy advantages while preserving their sign, requiring no intermediate labels or extra rollouts. Evaluated on ALFWorld, WebShop, and SearchQA across Qwen3-4B and Qwen3-8B, RICA improves over GRPO and strong self-distillation baselines, reaching 79.7% ALFWorld success (+11.5 points over GRPO) and 88.2 WebShop Score at 8B, with 4B ablations showing gains from outcome calibration, terminal conditioning, and token weighting. Code is available at https://github.com/fantasyjjay/RICA-OPSD

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Junjie Guan, Jichao Wang, Lingfang Zeng, Haibing Yin, Xiaofeng Huang, Chenyang Wang, Changyuan Li, Fei Yang, Wen Cheng
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/fantasyjjay/RICA-OPSD](https://github.com/fantasyjjay/RICA-OPSD)
- 阅读深度：metadata
