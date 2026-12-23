---
title: "Fast and Accurate 2:4 Pruning with Per-Block Column Permutations"
description: "Semi-structured 2:4 sparsity is the only weight-sparsity pattern that GPUs accelerate across both prefill and decoding, but pruning a large language model to 2:4 loses far more accuracy than 50\\% unstructured pruning."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.33774) · [PDF](https://arxiv.org/pdf/2612.33774)

## 一句话摘要

Semi-structured 2:4 sparsity is the only weight-sparsity pattern that GPUs accelerate across both prefill and decoding, but pruning a large language model to 2:4 loses far more accuracy than 50\% unstructured pruning.

## 为什么值得关注

待编辑增强。

## 摘要原文

Semi-structured 2:4 sparsity is the only weight-sparsity pattern that GPUs accelerate across both prefill and decoding, but pruning a large language model to 2:4 loses far more accuracy than 50\% unstructured pruning. This loss comes from collisions where multiple important weights fall into the same group of four. Existing channel-permutation methods reduce these collisions, but they share a single permutation across the entire weight matrix. We introduce \textbf{block-permuted 2:4} (\method{}), which divides each weight matrix into blocks of $H = 64$ rows and gives every block its own column permutation. Standard 2:4 kernels cannot apply a different permutation to each block of rows and applying the permutations outside the kernel adds runtime overhead, so we co-design the \method{} format with custom sparse tensor core kernels for Ampere and Blackwell GPUs that eliminate most of this overhead. On Llama-2-7B and Llama-3.1-8B, training-free \method{} achieves lower perplexity and higher zero-shot accuracy than every training-free 2:4 method and learned per-matrix permutation, lowering Llama-2-7B WikiText-2 perplexity from 9.9--12.1 to 7.9 compared with 6.8 for unstructured pruning. Its advantage over per-matrix permutations persists through 200M tokens of recovery fine-tuning, and within 10M tokens it surpasses MaskLLM's learned mask. End to end on Llama-2-7B, our fp16 kernels run prefill from 2048 tokens at 95--98\% of NVIDIA cuSPARSELt's speed (1.30--1.39$\times$ faster than dense) and decode at 0.94--1.08$\times$ cuSPARSELt (1.27--1.59$\times$ faster than dense), while our fp8 kernels on Blackwell match or exceed cuSPARSELt.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning, sparsity
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zitong Li, Zijun Sun, Yanning Shen, Aparna Chandramowlishwaran
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
