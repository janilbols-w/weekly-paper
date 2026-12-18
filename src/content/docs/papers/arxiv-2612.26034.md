---
title: "ReTree: Reusing Target-Scored Branches for Training-Free Speculative Decoding to Accelerate LLM Inference"
description: "Speculative decoding accelerates large language model inference by drafting tokens cheaply and verifying them in parallel."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.26034) · [PDF](https://arxiv.org/pdf/2612.26034)

## 一句话摘要

Speculative decoding accelerates large language model inference by drafting tokens cheaply and verifying them in parallel.

## 为什么值得关注

待编辑增强。

## 摘要原文

Speculative decoding accelerates large language model inference by drafting tokens cheaply and verifying them in parallel. When exact tree verification stops at a mismatch, the decoder can leave a target-supported sibling and its already scored descendants unused. We propose ReTree, a training-free decoder that checks how often a candidate appeared at a mismatch with the same target token, compares their target probabilities at the current node, and applies a stop-token guard. ReTree continues along a recovered branch using the original logits within the same tree budget. A request-local path prior guides candidate allocation. At temperature 0 with a 16-node budget, ReTree achieves 9.3-10.5% higher decoding speedup and 11.8-12.9% greater mean accepted length than DDTree, averaged over seven tasks on Qwen3-4B and Qwen3-8B. On 400 held-out MATH-500 problems, greedy accuracy remains close to DDTree's on both models. On Qwen3-4B, the speedup advantage over DominoTree is more pronounced at larger tree budgets. The ablations show a speed gain from sibling recovery.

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

- 作者：Yongji Long, Jintao Li, Hanlin Xu, Shijun Liang, Yaojie Zhang, Chengjun Zhan, Fengyu Sun, Yun Li
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
