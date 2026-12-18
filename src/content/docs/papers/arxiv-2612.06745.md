---
title: "Dual-Stream Agentic Memory Construction and Evaluation for Long-Term Persona-Driven Conversational Systems"
description: "In long-term persona-driven dialogue, interaction histories often exceed the context window of large language models."
---

**评分：46/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.06745) · [PDF](https://arxiv.org/pdf/2612.06745)

## 一句话摘要

In long-term persona-driven dialogue, interaction histories often exceed the context window of large language models.

## 为什么值得关注

待编辑增强。

## 摘要原文

In long-term persona-driven dialogue, interaction histories often exceed the context window of large language models. External agentic memory frameworks are therefore used to retain past information. Existing frameworks predominantly store objective facts while deferring persona-specific interpretation to response generation, during which role cues are easily diluted across long retrieved contexts. This article contributes a dialogue dataset, a dual-stream memory framework, and systematic evaluation. First, RoleMemo is constructed across 2,052 personas in 23 domains and histories up to 256k tokens, with separate training and evaluation splits over four reasoning tasks and separate retrieval metrics for objective facts and persona-conditioned interpretations (termed insights). Second, a dual-stream framework, DualMem, is proposed to derive persona-conditioned insights during memory construction. It builds linked factual and insight streams inside a unified memory bank, with a 4-billion-parameter constructor trained via supervised fine-tuning and reinforcement learning on RoleMemo. On the RoleMemo evaluation split, zero-shot baselines driven by 685-billion-parameter models capture factual details but rarely retain persona-conditioned insights. In contrast, DualMem outperforms all eight memory baselines in factual and insight retrieval as well as dialogue quality at lower estimated construction cost. Further analyses demonstrate 7.20x history compression and consistent gains across construction models, retrieval depths, and judges.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: unified memory
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Rongsheng Zhang, Ruofan Hu, Weijie Chen, Jiji Tang, Shengyang Xu, Junnan Ren, Tangjie Lv, Tao Jin, Zhou Zhao
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
