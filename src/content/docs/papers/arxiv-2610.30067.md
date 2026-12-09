---
title: "GoiBERT: Compact Vietnamese Language Models via Two-Stage Knowledge Distillation"
description: "Vietnamese pre-trained encoders have improved rapidly, but the strongest ones are large, multilingual-vocabulary models or depend on external word segmentation, which makes them costly to deploy."
---

**评分：48/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2610.30067) · [PDF](https://arxiv.org/pdf/2610.30067)

## 一句话摘要

Vietnamese pre-trained encoders have improved rapidly, but the strongest ones are large, multilingual-vocabulary models or depend on external word segmentation, which makes them costly to deploy.

## 为什么值得关注

待编辑增强。

## 摘要原文

Vietnamese pre-trained encoders have improved rapidly, but the strongest ones are large, multilingual-vocabulary models or depend on external word segmentation, which makes them costly to deploy. We present \textbf{GoiBERT}, a family of two compact Vietnamese encoders with 26M and 49M parameters that operate directly on raw text. GoiBERT is trained in two stages. It first learns general representations from a Vietnamese encoder that shares its tokenizer, and is then distilled on each task with soft labels produced out of fold, so the teacher never labels examples it was trained on. Across eight benchmarks covering text classification, aspect-based sentiment analysis, natural language inference, and named entity recognition, GoiBERT-large matches or exceeds existing compact Vietnamese encoders while using less than half their parameters and running twice as fast. Controlled ablations show that the out-of-fold construction is what makes task distillation work: soft labels from a teacher that has seen the training data give no gain at all. GoiBERT-base retains 99\% of BamiBERT's performance at a quarter of its size. Our analysis shows that compression is nearly lossless for sentiment and classification tasks but remains costly for inference and entity recognition, which points to clear directions for future work. Our code and models are available at: https://github.com/Nhantran65/GoiBERT.git

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Quang Anh Kiet Tran, Nam Anh Tran, Manh Hung Trinh, Thanh Danh Le, Khang Nhat Hoang Vo, Huynh Dai Nhan Tran
- 发布：2026-10-22；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/Nhantran65/GoiBERT.git](https://github.com/Nhantran65/GoiBERT.git)
- 阅读深度：metadata
