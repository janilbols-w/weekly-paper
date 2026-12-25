---
title: "Multilingual Financial Embeddings via Multi-Stage Ensemble Distillation: A Controlled Study"
description: "Adapting text embeddings to the financial domain often trades multilingual ability for domain terminology."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.38621) · [PDF](https://arxiv.org/pdf/2612.38621)

## 一句话摘要

Adapting text embeddings to the financial domain often trades multilingual ability for domain terminology.

## 为什么值得关注

待编辑增强。

## 摘要原文

Adapting text embeddings to the financial domain often trades multilingual ability for domain terminology. We study a three-stage distillation pipeline on a trilingual Arabic, German, and English regulatory corpus: contrastive fine-tuning (Stage~I), distillation from LLM relevance preferences (Stage~II), and ensemble distillation of both into one 278M student (Stage~III). Our findings are mixed. First, the non-adapted mE5-base encoder is hard to beat: it is stronger on most tasks, and distilling it alone into a fresh student matches it. Second, aggressive contrastive fine-tuning damages the encoder, and ensemble distillation recovers much of the loss (about 9 points on a four-task average over the documented Stage~I recipe, stable across three seeds), with the base-encoder member of the ensemble playing an important role. Third, a gentler Stage~I recipe and training-free weight interpolation with the base encoder (WiSE-FT) recover most of the remaining loss, and interpolating the distilled student slightly exceeds the base encoder on average (three seeds; the weight was not chosen on held-out data). The student is as cheap to serve as mE5-base and encodes 1.9 times faster than BGE-M3, but it stays well below mE5-base on multilingual retrieval, and stage-order ablations are inconclusive.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Farizeh Aldabbas, Tobias Deu{\ss}er, Hossam Elsafty, Rafet Sifa
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
