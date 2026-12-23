---
title: "How Predictable Is Expert Routing in MoE Models?"
description: "Mixture-of-Experts (MoE) models have pushed the frontier of open language models by scaling parameters without scaling per-token compute."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > MoE 路由与专家优化

[论文原文](https://arxiv.org/abs/2612.13265) · [PDF](https://arxiv.org/pdf/2612.13265)

## 一句话摘要

Mixture-of-Experts (MoE) models have pushed the frontier of open language models by scaling parameters without scaling per-token compute.

## 为什么值得关注

待编辑增强。

## 摘要原文

Mixture-of-Experts (MoE) models have pushed the frontier of open language models by scaling parameters without scaling per-token compute. Many parts of an MoE system need to know which experts a token will use before the router selects them, from loading experts held in slower memory to balancing expert load and speculating on future tokens. This raises a basic question: how much of a model's future computation is already decided by its past? We formalize this question in a unified framework that extends routing prediction from the current token to future decoding steps, and we measure how much each signal, within and across layers and steps, contributes to predicting future routing. Across eighteen MoE models, we find that (1) about 90% of expert activation is predictable for the next token, while after 64 steps it drops to only about 17%; (2) a trained predictor can recover about half of this predictability for the next step, and the remainder depends on tokens not yet sampled; and (3) prediction pays off on the edge and when planned over windows of tokens, saving 12% to 14% of modeled decode time when caching experts for a single user over a slow link.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: expert routing
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Daize Dong, Ximeng Sun, Shwai He, Huanwei Di, Ang Li, Hongyi Wang, Jiang Liu
- 发布：2026-12-08；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/DaizeDong/moe-routing-predictability](https://github.com/DaizeDong/moe-routing-predictability)
- 阅读深度：metadata
