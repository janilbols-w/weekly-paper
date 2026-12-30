---
title: "Towards Optimal Quality-Speed Trade-off: The Spectral Geometry of Parallel Decoding in Masked Diffusion Language Models"
description: "Masked diffusion language models unmask multiple tokens per forward pass, yet parallel decoding breaks reasoning and code whenever coupled tokens commit simultaneously."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.41789) · [PDF](https://arxiv.org/pdf/2612.41789)

## 一句话摘要

Masked diffusion language models unmask multiple tokens per forward pass, yet parallel decoding breaks reasoning and code whenever coupled tokens commit simultaneously.

## 为什么值得关注

待编辑增强。

## 摘要原文

Masked diffusion language models unmask multiple tokens per forward pass, yet parallel decoding breaks reasoning and code whenever coupled tokens commit simultaneously. Using the Efron-Stein interaction decomposition, we prove that parallel distortion equals to second order the energy of token groups whose latest-revealed members tie in the same round, and that merging rounds in time creates those exact spatial ties. On a switching-edge family with state-dependent conditioning, every static schedule suffers a linear round gap against adaptive last-touch reservation, while unguarded early self-fills cross a sharp Brier reliability threshold even as raw predictive KL stays strictly positive. Counterfactual probing on Dream-7B and LLaDA-8B uncovers a matching raw-KL versus Brier inversion across split policies, showing why dependency signals must pair with reliability gating. Guided by these principles, we introduce LastTouch, a training-free decoder combining reliability-gated value-sensitive influence with last-touch reservation that advances the quality-latency frontier across mathematical reasoning and code generation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: parallel decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Chiwun Yang, Xiaoyu Li
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
