---
title: "When Does Contrastive Distillation Help? Contrastive Learning Strategy and Student Architecture in Dialogue Summarization"
description: "Contrastive distillation from large language model teachers has emerged as an effective method for training small language models on dialogue summarization tasks."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.30771) · [PDF](https://arxiv.org/pdf/2612.30771)

## 一句话摘要

Contrastive distillation from large language model teachers has emerged as an effective method for training small language models on dialogue summarization tasks.

## 为什么值得关注

待编辑增强。

## 摘要原文

Contrastive distillation from large language model teachers has emerged as an effective method for training small language models on dialogue summarization tasks. However, prior work has primarily evaluated this approach on encoder-decoder student models with fixed training resources, leaving its dependencies on training strategy and student architecture largely unexamined. We conduct an empirical investigation of LLM as teacher contrastive distillation along these two axes. First, we evaluate margin based contrastive learning across four resource configurations on BART-Base, applying pairwise Wilcoxon signed rank tests to assess statistical robustness. Second, we extend the comparison to a decoder only student (Qwen2.5-0.5B) under the canonical configuration. Our analysis reveals that the benefit of contrastive learning over standard finetuning is resource dependent: it emerges robustly only under sufficient data and training duration, where contrastive learning trades lexical overlap for semantic quality gains. The architectural extension reveals that the decoder only student exhibits differential sensitivity to contrastive objectives, margin variants achieve competitive performance on coherence, BERTScore, and consistency but do not yield the same broad improvements observed in the encoder-decoder model.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Fadhlan Nazhif Azizy, Ahmad Rizki, Ayu Purwarianti, Muhammad Fadhil Amri, Ganjar Widiatmansyah, Evan Purnama
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
