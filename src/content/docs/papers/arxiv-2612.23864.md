---
title: "Warnan: Large-Scale Nepali Language Adaptation through Continual Pretraining and Instruction Tuning"
description: "Despite their multilingual capabilities, large language models (LLMs) continue to underperform on low-resource languages such as Nepali, which is spoken by over 30 million people."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.23864) · [PDF](https://arxiv.org/pdf/2612.23864)

## 一句话摘要

Despite their multilingual capabilities, large language models (LLMs) continue to underperform on low-resource languages such as Nepali, which is spoken by over 30 million people.

## 为什么值得关注

待编辑增强。

## 摘要原文

Despite their multilingual capabilities, large language models (LLMs) continue to underperform on low-resource languages such as Nepali, which is spoken by over 30 million people. In this work, we investigate the effectiveness of large-scale parameter-efficient continual pretraining (CPT) for low-resource language adaptation. We introduce Warnan, a family of Nepali-adapted LLMs comprising Warnan-Lite (12B) and Warnan-Large (31B). We construct a deduplicated corpus of 12.14B Nepali tokens and select Gemma 4 as our base model family following a comparative tokenizer analysis. We perform LoRA-based CPT followed by supervised instruction tuning on 120K samples spanning question answering, summarization, and English-to-Nepali translation. At both model scales, CPT reduces held-out Nepali bits-per-byte by approximately 31%, improves Nepali Global-MMLU accuracy by 2.3 percentage points and NeCCo accuracy by 2.5-3.5 percentage points, while reducing English MMLU accuracy by less than one percentage point. Both instruction-tuned models outperform their official Gemma 4 counterparts in chrF++ and LLM-based evaluation scores across all three tasks. Controlled ablations establish the contribution of CPT to downstream performance and characterize the effect of LoRA rank. A human preference study involving 20 native Nepali speakers further supports these findings, with Warnan-Large preferred in 418 of 600 judgments across 30 questions. Finally, FP8 and INT4 quantization reduce checkpoint size by up to 3.3x with limited degradation in downstream performance. Our results demonstrate the effectiveness of large-scale parameter-efficient continual pretraining for improving low-resource language capabilities while largely preserving existing English knowledge as measured by MMLU.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp8, int4, quantization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Sagar Giri, Haitz S\'aez de Oc\'ariz Borde, Saksham Sapkota, Yash Raj Shrestha, Prashnna K Gyawali, Binod Bhattarai
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
