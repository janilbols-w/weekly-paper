---
title: "DEX: Parallel Depth Exploration for Speculative Decoding"
description: "Autoregressive LLM decoding processes every generated token through the full layer stack, even though many tokens become available at intermediate depths."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2606.29223) · [PDF](https://arxiv.org/pdf/2606.29223)

## 一句话摘要

Autoregressive LLM decoding processes every generated token through the full layer stack, even though many tokens become available at intermediate depths.

## 为什么值得关注

待编辑增强。

## 摘要原文

Autoregressive LLM decoding processes every generated token through the full layer stack, even though many tokens become available at intermediate depths. Existing lossless depth-adaptive methods exploit this redundancy by choosing a single non-final exit depth and verifying its drafts with the final-depth model. However, our measurements show that this selection-based strategy leaves substantial headroom: choosing an exit too late wastes computation, while choosing one too early triggers fallback and discards dependent drafts. We propose Depth Exploration Decoding (DEX), a lossless speculative decoding algorithm that replaces single-depth selection with parallel exploration over multiple candidate depths. At each commit position, DEX validates candidates against the final-depth reference, commits the final-depth token, and collapses the exploration lattice to retain only reusable branch states. This expand-commit-collapse procedure preserves equivalence to standard autoregressive decoding while reducing the latency of generating each token. Across early-exit-trained and standard LLMs, DEX outperforms representative depth-selection baselines and achieves up to 61% higher decoding speed than the strongest depth-selection baseline. Moreover, DEX improves as the explored depths become finer, showing that parallel depth exploration provides a scalable way to exploit the underused depth axis of LLM decoding.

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

- 作者：Weisi Yang, Zipeng Sun, Stephen Xia
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
