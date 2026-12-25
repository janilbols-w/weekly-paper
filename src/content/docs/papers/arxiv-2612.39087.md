---
title: "Reusing Parallel Drafters Across Models and Tokenizers for Speculative Decoding"
description: "Parallel drafters such as DFlash achieve state-of-the-art speedups in speculative decoding."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.39087) · [PDF](https://arxiv.org/pdf/2612.39087)

## 一句话摘要

Parallel drafters such as DFlash achieve state-of-the-art speedups in speculative decoding.

## 为什么值得关注

待编辑增强。

## 摘要原文

Parallel drafters such as DFlash achieve state-of-the-art speedups in speculative decoding. However, they are target-specific because they condition on the hidden states of the target LLM. Training a new drafter from scratch for every target is costly, while new LLMs are released frequently. We therefore propose DraftPort, a simple method that reuses trained DFlash drafters for new targets. With a small calibration set, DraftPort learns an affine map from the new target's hidden states to those the drafter was trained on. It also supports targets with a different tokenizer by pairing the tokens that end at the same character. This simple method is enough to transfer a drafter across model families. A DFlash drafter trained for Qwen3-4B accelerates Ministral-3-14B by 2.3-2.6x on average without further training. Training a drafter from scratch requires about 87x the compute of our adaptation to reach the same speedup. On targets that already have their own DFlash drafters, the reused drafters nearly match the speedups of these dedicated drafters.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Kai Syun Hou, James Kwok
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
