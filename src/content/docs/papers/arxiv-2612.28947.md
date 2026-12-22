---
title: "Bilge-9B on a Single Laptop: A Local Evaluation of a Turkish Base Language Model against Gemma-2-9b and Qwen3-8B"
description: "Bilge-9B-Base is an open-weight Turkish base model that TUBITAK BILGEM released in December 2026, and its developers have not published the protocol behind the benchmark scores on its model card."
---

**评分：42/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.28947) · [PDF](https://arxiv.org/pdf/2612.28947)

## 一句话摘要

Bilge-9B-Base is an open-weight Turkish base model that TUBITAK BILGEM released in December 2026, and its developers have not published the protocol behind the benchmark scores on its model card.

## 为什么值得关注

待编辑增强。

## 摘要原文

Bilge-9B-Base is an open-weight Turkish base model that TUBITAK BILGEM released in December 2026, and its developers have not published the protocol behind the benchmark scores on its model card. We evaluate the model on one laptop with 64 GB of unified memory and compare it with two base models of the same size, Gemma-2-9b and Qwen3-8B-Base, under one fixed protocol. The evaluation covers ten multiple-choice tasks with 9,071 items, 2,400 minimal pairs from TurBLiMP, and 511,026 characters of Turkish text. Bilge-9B obtains the best result of the three models in Turkish grammar (95.4% on TurBLiMP), in the prediction of recent Turkish text (0.671 bits per character), and in tokenizer efficiency (1.55 tokens per word). It also has the highest accuracy on two small question sets on Turkish culture and proverbs that we wrote for this study, although its margin over Gemma-2-9b on these sets is not statistically significant. Gemma-2-9b is ahead on all six Turkish benchmarks of reading comprehension, commonsense, and curriculum knowledge, by up to 17.6 points. Quantization to 4 bits reduces the memory of Bilge-9B from 16.9 to 4.8 GB and costs it up to 9.7 points of accuracy, whereas Gemma-2-9b loses at most 2.1 points. The weights of Bilge-9B are uncorrelated with those of Qwen3-8B, which is consistent with training from scratch.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: unified memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：\.{I}slim \"{O}calan, Ferhat U\c{c}ar, Sercan Karaka\c{s}
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
