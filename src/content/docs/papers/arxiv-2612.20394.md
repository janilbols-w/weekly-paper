---
title: "SHORE: Parallel Decoding of Masked Diffusion LLMs under Spatial Uncertainty"
description: "Masked diffusion large language models (dLLMs) generate tokens in parallel by iteratively unmasking a response canvas within a fixed forward-pass budget."
---

**评分：48/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.20394) · [PDF](https://arxiv.org/pdf/2612.20394)

## 一句话摘要

Masked diffusion large language models (dLLMs) generate tokens in parallel by iteratively unmasking a response canvas within a fixed forward-pass budget.

## 为什么值得关注

待编辑增强。

## 摘要原文

Masked diffusion large language models (dLLMs) generate tokens in parallel by iteratively unmasking a response canvas within a fixed forward-pass budget. Abandoning left-to-right order introduces spatial uncertainty over where a response ends and which masked slots can be committed together. Ranking slots independently can cause premature truncation and same-pass repetition, whereas fixed blocks restrict lookahead and static positional schedules remain sensitive to canvas length. We propose SHORE, a training-free decoder that addresses both global boundary and local positional uncertainty without extra forward passes. Globally, change-point horizon pacing separates active content from tail padding, scales per-pass quotas by entropy, and reopens premature stops within budget. Locally, readout-aligned footprint repulsion spaces out uncertain near-duplicates without delaying confident adjacent tokens. At 64 passes, SHORE improves mean accuracy over the strongest baseline across four math and code benchmarks by 14.77 percentage points on LLaDA-8B and 17.54 on Dream-7B. It remains robust across the tested canvas lengths, transfers directly to Chinese math, and adapts to base models through a structural stopping rule. On a matched timing panel, 32-pass SHORE with horizon-guided dual KV caching achieves lower latency and higher pooled accuracy than 64-pass cached semi-autoregressive decoding. Our code is available at https://github.com/sugarblock233/SHORE.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: parallel decoding
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Junzhao Huang, Tai Yu, Yiming Zhou, Ziyi Guo, Zhenhua Xu, Fengqi Yu, Yunyang Lu, Ziqian Gao, Changchun Zhou, Liang Xie
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/sugarblock233/SHORE](https://github.com/sugarblock233/SHORE)
- 阅读深度：metadata
