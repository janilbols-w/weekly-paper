---
title: "CD-Spec: Lossless Cross-Block Self-Speculative Decoding for Continuous Diffusion Language Models"
description: "Continuous diffusion and flow language models (CDLMs) achieve strong reasoning, coding, and instruction-following performance through iterative bidirectional refinement."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.49068) · [PDF](https://arxiv.org/pdf/2612.49068)

## 一句话摘要

Continuous diffusion and flow language models (CDLMs) achieve strong reasoning, coding, and instruction-following performance through iterative bidirectional refinement.

## 为什么值得关注

待编辑增强。

## 摘要原文

Continuous diffusion and flow language models (CDLMs) achieve strong reasoning, coding, and instruction-following performance through iterative bidirectional refinement. However, in blockwise generation, waiting for each block to finish all $T$ refinement steps before starting the next limits decoding speed, while shortcuts that skip steps or alter the sampler can compromise generation quality. We find that a block's interim predicted token sequence often matches its final output well before step $T$, even as its continuous state continues to evolve. We propose a training-free, algorithmically lossless cross-block self-speculative trajectory pipeline, CD-Spec, that uses these interim predictions as provisional prefixes to advance the active block and a cascade of future blocks together in one packed forward pass. For models where earlier blocks influence later ones solely through committed discrete tokens, confirming provisional prefixes lets downstream blocks directly retain their completed steps along native serial trajectories. When interim predictions shift, mid-flight hot-swap redirects downstream blocks to the updated prefix, while a bounded Vault caches detached trajectories and restores them if an earlier prefix recurs. To avoid wide-block compute saturation, a marginal-cost gate limits speculative depth using profiled GPU step latency. Across six configurations of four models from three families (Lafa, LLaCO, and Sigma) and four benchmarks, our pipeline achieves $1.50\times$--$4.94\times$ average decoding speedup without altering the native sampling rule.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Keyi Li, Ziao Xiao, Yufei Ma
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
