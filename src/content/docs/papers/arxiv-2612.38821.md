---
title: "Raster-200k: Exposing and Bridging the Modality Gap in Visually-Rendered Question Answering"
description: "Questions in screenshots, documents, and examination pages require multimodal large language models (MLLMs) to read visual text, locate evidence, and reason over shared visual content."
---

**评分：46/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.38821) · [PDF](https://arxiv.org/pdf/2612.38821)

## 一句话摘要

Questions in screenshots, documents, and examination pages require multimodal large language models (MLLMs) to read visual text, locate evidence, and reason over shared visual content.

## 为什么值得关注

待编辑增强。

## 摘要原文

Questions in screenshots, documents, and examination pages require multimodal large language models (MLLMs) to read visual text, locate evidence, and reason over shared visual content. We introduce Raster-200k, a Chinese-English visually-rendered question-answering benchmark comprising 206,889 question records across six capabilities, for paired evaluation across languages, domains, and page layouts. Its pages combine text, formulas, diagrams, tables, and native images, supporting paired comparisons of question-text access and single-question versus multi-question layouts. Across thirteen proprietary and open-weight models, overall accuracy ranges from 28.05% to 87.46%. Providing the question text alongside the image improves accuracy by more than 15 percentage points across three representative models spanning distinct families and scales, while page-layout effects vary by task. We propose Modality-Privileged On-Policy Distillation (MP-OPD) to bridge this gap without answer labels. The student first processes question images through recurrent latent tokens; a frozen, text-privileged teacher supplies token-level reverse-KL supervision along student-generated prefixes. MP-OPD improves overall accuracy over the base model by 10.12 percentage points. The dataset is available on Hugging Face (https://huggingface.co/datasets/CNhow/Raster-200k) and the code on GitHub (https://github.com/HonokaLLY/MP-OPD).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 8 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Linyi Li, Zhenyuan Chen, Zitang Wang, Ming-Ming Cheng, Xiang Li
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/HonokaLLY/MP-OPD](https://github.com/HonokaLLY/MP-OPD)
- 阅读深度：metadata
