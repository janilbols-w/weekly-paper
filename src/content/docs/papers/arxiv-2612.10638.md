---
title: "Student-Aware Distillation for Retrieval-Augmented Generation via Joint Fine-Tuning"
description: "Retrieval-Augmented Generation (RAG) improves language model generation by incorporating external documents, but most RAG systems rely on large language models (LLM) that are costly to deploy and difficult to fine-tune."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.10638) · [PDF](https://arxiv.org/pdf/2612.10638)

## 一句话摘要

Retrieval-Augmented Generation (RAG) improves language model generation by incorporating external documents, but most RAG systems rely on large language models (LLM) that are costly to deploy and difficult to fine-tune.

## 为什么值得关注

待编辑增强。

## 摘要原文

Retrieval-Augmented Generation (RAG) improves language model generation by incorporating external documents, but most RAG systems rely on large language models (LLM) that are costly to deploy and difficult to fine-tune. Knowledge distillation provides a natural way to transfer the capability of a large teacher model to a smaller student model. However, existing distillation methods mainly focus on the generator and neglect the interaction between retrieval and generation. In RAG, a retriever optimized for the teacher may not be optimal for the student, since smaller models can have different reasoning capacity and may require different retrieved evidence. In this paper, we study student-aware retrieval distillation for RAG, where both the student language model and retriever are trainable. We propose a joint distillation objective that transfers teacher knowledge while adapting the retriever to better support the student generation process. Experiments show that the proposed method outperforms pure distillation, and that models trained on individual datasets can generalize to mixed-source QA settings. Perplexity results also show clear improvements under the proposed objective, indicating that the retriever provides context more compatible with the student generation behavior.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ruijie Du, Yanning Shen
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
