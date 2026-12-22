---
title: "Improved Cross Tokenizer Distillation via Sequence Alignment Maximization"
description: "Strong open-source LLMs are now widely available, creating demand for efficient, scalable cross-tokenizer knowledge distillation (CTKD)."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.16905) · [PDF](https://arxiv.org/pdf/2612.16905)

## 一句话摘要

Strong open-source LLMs are now widely available, creating demand for efficient, scalable cross-tokenizer knowledge distillation (CTKD).

## 为什么值得关注

待编辑增强。

## 摘要原文

Strong open-source LLMs are now widely available, creating demand for efficient, scalable cross-tokenizer knowledge distillation (CTKD). However, the effectiveness of cross-tokenizer distillation is fundamentally bottlenecked by alignment between teacher and student tokenizers. In this work, we develop a method to improve sequence alignment between models by selectively reducing their vocabularies. The key insight is identifying exposure-closure, a structural property of the token deletion set of BPE tokenizers that ensures training-free, efficient and lossless probability transfer from the original tokenizer space to the reduced space. For a given heterogeneous model pair, we search for high-alignment vocabularies in the exposure-closed reduction space. Our method improves pairwise sequence alignment by 57 percentage points on Gemma4, Phi4 and Qwen3.5 models. Improved sequence alignment boosts the effectiveness of CTKD methods. On Gemma4-E2B $\to$ Qwen3.5-0.8B multilingual skill transfer, our CTKD approach beats baseline CTKD methods by a 2.1:1 win/loss ratio. These downstream distillation gains transfer well to other student families (Gemma4-E2B $\to$ Granite-4.0-1B-Base) and larger scales (Gemma4-12B $\to$ Qwen3.5-4B).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Mohd Abbas Zaidi, Anshumann, Akhil Kedia, Dong Shin, Kangwook Lee, Joohyung Lee
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
