---
title: "Ocyroe: Learning and Verifying Draft Trees for Long-Horizon Speculative Decoding"
description: "Tree-based speculative decoding accelerates autoregressive large language models by verifying branching multi-token continuations in parallel."
---

**评分：51/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.26162) · [PDF](https://arxiv.org/pdf/2612.26162)

## 一句话摘要

Tree-based speculative decoding accelerates autoregressive large language models by verifying branching multi-token continuations in parallel.

## 为什么值得关注

待编辑增强。

## 摘要原文

Tree-based speculative decoding accelerates autoregressive large language models by verifying branching multi-token continuations in parallel. However, in long-horizon generation with large contexts and extended outputs, draft trees lose speedup to two bottlenecks: uncalibrated drafts discard likely continuations under finite tree budgets, while unified masked verification inflates latency with context length and concurrency. In this paper, we introduce Ocyroe, a framework that addresses both bottlenecks across draft-tree training and verification. For training, Ocyroe distills draft-tree models from soft target distributions over full trajectories, supervising both candidate token selection and path-conditional branch scoring so draft probabilities stay calibrated throughout long generations. For verification, Ocyroe decomposes tree attention into an unmasked prefix pass and a masked suffix pass combined via log-sum-exp merging, confining the tree mask to the compact draft tree rather than the full context. Across Qwen3-4B, 8B, and 14B on reasoning, coding, and agent benchmarks in thinking mode, Ocyroe consistently achieves the highest acceptance length and delivers up to 4.19x lossless speedup over autoregressive decoding, with strong gains in long-context and concurrent serving. Code is available at https://github.com/hzeng2000/Ocyroe.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Hui Zeng, Xinran Wei, Wenxuan Hou, Zixiang Wei, Xuwen Xiang, Hui Li, Tianyang Zheng, Fusong Ju, Huanhuan Xia, Pengfei Yang
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/hzeng2000/Ocyroe](https://github.com/hzeng2000/Ocyroe)
- 阅读深度：metadata
