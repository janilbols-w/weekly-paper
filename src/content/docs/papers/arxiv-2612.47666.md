---
title: "Block Recurrent Full-Bandwidth Transformer"
description: "Full-Bandwidth Transformer (FBT) feeds each position's final hidden state back into the next position, improving generation quality at practically no cost when decoding token by token."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.47666) · [PDF](https://arxiv.org/pdf/2612.47666)

## 一句话摘要

Full-Bandwidth Transformer (FBT) feeds each position's final hidden state back into the next position, improving generation quality at practically no cost when decoding token by token.

## 为什么值得关注

待编辑增强。

## 摘要原文

Full-Bandwidth Transformer (FBT) feeds each position's final hidden state back into the next position, improving generation quality at practically no cost when decoding token by token. But this same recurrence makes token scoring sequential, so speculative decoding cannot verify drafts in parallel in one forward pass. We propose the Block Recurrent Full-Bandwidth Transformer (Block FBT), where we partition sequences into small blocks, and every position reads all latents before its block through attention. Block FBT keeps latent recurrence across blocks but removes it within each block, so one forward pass verifies a block of drafts exactly. Block FBT is trained on random blocks, and during inference we dynamically partition the sequence according to the accepted drafts. We pretrain and fine-tune transformers, FBT, and Block FBT at 196M and 897M parameters and evaluate them on GSM8K, MATH-500, and held-out OpenMathInstruct-2 problems. Under serial decoding (i.e., one token at a time), Block FBT nearly matches the accuracy of standard FBT. Under speculative decoding, the 897M Block FBT achieves about the same 1.6-2.9 times speedup as a standard transformer with 4 drafts, compared to serial decoding. It loses a bit of accuracy, 0.6 and 1.9 points with 2 and 4 drafts, due to the reduced latent feedback, but still wins over a standard transformer without latent feedback. In contrast, standard FBT loses 5-11 points unless it adds a pipelined correction pass, which raises its compute per token by about 70% and hurts throughput at larger batch sizes.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Max Yu, Zheyang Xiong, Xi Wang
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
