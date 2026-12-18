---
title: "DSpruce: Shortlist-Restricted Serial Correction for Parallel Block Speculative Decoding"
description: "Parallel block drafters accelerate speculative decoding by predicting an entire block of future tokens in one forward pass."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.25909) · [PDF](https://arxiv.org/pdf/2612.25909)

## 一句话摘要

Parallel block drafters accelerate speculative decoding by predicting an entire block of future tokens in one forward pass.

## 为什么值得关注

待编辑增强。

## 摘要原文

Parallel block drafters accelerate speculative decoding by predicting an entire block of future tokens in one forward pass. However, they predict each position without knowing which tokens were chosen at earlier positions, causing drafted tokens to conflict with one another and fail verification early. Existing sequential heads restore these token-to-token dependencies after the parallel pass, but they either project across the full vocabulary at a cost proportional to vocabulary size or renormalize probabilities within a small candidate set while discarding all remaining tokens. To resolve this trade-off, we introduce DSpruce, a speculative decoding framework with shortlist-restricted serial correction. DSpruce attaches a small recurrent head to a parallel drafter and updates scores only for the top-$M$ candidate tokens while leaving all other scores unchanged. Because the remaining scores do not change, DSpruce precomputes their maximum and normalization sum once in parallel, preserving the full-vocabulary distribution at a per-step cost independent of vocabulary size. Sharing this single parallel pass across branches, DSpruce advances only its recurrent state along each branch to build conditional draft trees without retraining. Across eight benchmarks on Qwen3-4B, Qwen3-8B, and Qwen3.5-4B, DSpruce reaches a mean acceptance length above 12 tokens at $N=256$ ($2.0\times$ DFlash and $1.2\times$ MFD) and accelerates autoregressive decoding by up to $11.4\times$ in Transformers ($1.6\times$ MFD and $1.8\times$ DARTree), $7.2\times$ in vLLM ($1.6\times$ DFlash), and $6.5\times$ in SGLang ($1.1\times$ MFD and $1.6\times$ DFlash).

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

- 作者：Shiyu Nagao, Akihiro Inokuchi
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
