---
title: "LexA: Scaling Language Model Adaptation Beyond GPU Memory"
description: "Parameter-efficient fine-tuning (PEFT) enables adaptation of pretrained language models, but scaling trainable capacity typically increases GPU memory costs."
---

**评分：50/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.45385) · [PDF](https://arxiv.org/pdf/2612.45385)

## 一句话摘要

Parameter-efficient fine-tuning (PEFT) enables adaptation of pretrained language models, but scaling trainable capacity typically increases GPU memory costs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Parameter-efficient fine-tuning (PEFT) enables adaptation of pretrained language models, but scaling trainable capacity typically increases GPU memory costs. We introduce LexA, a CPU-backed lexical adapter that scales post-training capacity through a CPU-resident embedding bank coupled with a compact GPU-resident module. LexA selects informative lexical patterns from the adaptation corpus and integrates their embeddings into the frozen backbone through context-dependent gating. Predictable lexical addressing enables early prefetching and fine-grained CPU-GPU transfers, while sparse access and deferred optimizer updates enable efficient training with the embedding bank residing in CPU memory. On a synthetic biography benchmark, expanding the lexical bank from 4K to 128K entries improves QA accuracy from 26.65% to 88.76% while keeping GPU-resident adapter parameters fixed at 10.10M, outperforming BoRA's 71.81% with 43.59M parameters. LexA also improves knowledge acquisition on WikiDYK (33.63% vs. 25.64% for LoRA) and achieves comparable or better performance on downstream tasks. Scaling the CPU-resident bank from 16K to 256K entries maintains nearly constant training throughput with modest GPU memory growth. Code is available at https://github.com/woominsong/LexA.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Woomin Song, JB Kim, Daewon Choi, Saket Dingliwal, Jinwoo Shin, Aram Galstyan
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/woominsong/LexA](https://github.com/woominsong/LexA)
- 阅读深度：metadata
