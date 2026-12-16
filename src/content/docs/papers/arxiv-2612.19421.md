---
title: "Coherent Parallel Drafting for Speculative Decoding in Looped Language Models"
description: "Recurrent parallel drafting leverages the multi-token predictive capabilities of looped language models, yet its effectiveness deteriorates substantially under stochastic sampling."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.19421) · [PDF](https://arxiv.org/pdf/2612.19421)

## 一句话摘要

Recurrent parallel drafting leverages the multi-token predictive capabilities of looped language models, yet its effectiveness deteriorates substantially under stochastic sampling.

## 为什么值得关注

待编辑增强。

## 摘要原文

Recurrent parallel drafting leverages the multi-token predictive capabilities of looped language models, yet its effectiveness deteriorates substantially under stochastic sampling. We identify refinement--sampling mismatch as a structural source of this inefficiency, whereby independently sampled drafts may diverge from the trajectory along which recurrent computation has accumulated. Our analysis reveals trajectory coherence as a critical link between predictive fidelity and decoding efficiency. Motivated by this insight, we introduce \textbf{C}oherent \textbf{P}arallel \textbf{D}rafting (\textbf{CPD}), which integrates coupled stochastic refinement into the native latent computation of looped models. We establish lossless decoding with stateful recurrent proposals under both token-level and block-level verification for arbitrary fixed refinement budgets. Extensive experiments demonstrate that CPD improves the utilization of recurrent computation and recovers a substantial portion of the greedy--sampling gap, without additional training or model forward passes.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Tianyi Zhao, Chen Chen
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
