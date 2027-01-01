---
title: "Cache Once, Adapt Loops in Looped Diffusion Language Models"
description: "Looped diffusion language models run a shared block of layers for several loops within each denoising step."
---

**评分：40/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](https://arxiv.org/abs/2612.48709) · [PDF](https://arxiv.org/pdf/2612.48709)

## 一句话摘要

Looped diffusion language models run a shared block of layers for several loops within each denoising step.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped diffusion language models run a shared block of layers for several loops within each denoising step. Their default decoder restarts the loops at every step and keeps a cache for every loop, although consecutive steps differ by only a few tokens. We find that the remedy of autoregressive looped models, fewer loops reading the deepest cache, fails here: tokens restarted from noise gain much less from that cache than tokens continuing from the previous step, and may even be harmed. We therefore propose COAL (Cache Once, Adapt Loops), a training-free decoder that carries loop states across steps, keeps one cache copy per layer, and adds loops only when the states have not settled, judged by their change or by the surprisal of newly committed tokens. For models converted from autoregressive ones, whose committed tokens encode the next token, COAL instead caches the first two loops without carrying states. A short probe of three model properties configures COAL for a new model. Across the evaluated Basil and ALoDLM settings on mathematical reasoning and code generation, pooled accuracy differences range from -0.9 to +0.5 points; on language modeling with LDLM, per-token loss changes by at most 0.003. COAL reduces sequential layers on both block-wise families and KV storage on all three. Code is available at https://github.com/CodeFernVoyager/COAL.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: code generation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Qi Lu, Wenrui Zhu, Yiran Zhu, Zilin Li, Xuran Wang, Chuhan Song, Yucheng Zhao, Wei Yang, Wencheng Ye, Yinqiao Lu, Xiaopeng Tan, David Yuanda Gan, Zitao Su, Yuhua Jiang
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/CodeFernVoyager/COAL](https://github.com/CodeFernVoyager/COAL)
- 阅读深度：metadata
