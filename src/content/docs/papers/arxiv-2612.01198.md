---
title: "NeuroBlu Medication Insights Model: Expert-Reviewed LLM Pre-Annotation and Quantization for Efficient Medication Extraction from Clinical Notes"
description: "Medication information in psychiatric records, such as dose changes, reasons for change and side effects, is documented as free text."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.01198) · [PDF](https://arxiv.org/pdf/2612.01198)

## 一句话摘要

Medication information in psychiatric records, such as dose changes, reasons for change and side effects, is documented as free text.

## 为什么值得关注

待编辑增强。

## 摘要原文

Medication information in psychiatric records, such as dose changes, reasons for change and side effects, is documented as free text. Fine-tuned language models can extract it, but expert or clinician annotation time and the cost of serving 27B-parameter models limit their use. We tested whether (1) training on expert-reviewed LLM pre-annotations matches manual annotation at equal size, (2) more hybrid data improves extraction, and (3) FP8 and NVFP4 quantization preserve quality within a prespecified margin. The NeuroBlu medication insights model is MedGemma-27B fine-tuned with the same recipe on Gold (522 manually annotated notes), Hybrid (522 notes, few-shot LLM pre-annotation with expert review) and Gold+Hybrid (2,571 notes). We compared F1 with paired bootstrap confidence intervals over notes on a 256-note Gold test set, and BF16, FP8 and NVFP4 versions of Gold+Hybrid on 1,133 test notes, with non-inferiority tested at a 3-point F1 margin. Hybrid-only matched Gold-only for drug F1 (0.875 vs 0.869; +0.6, 95% CI -2.4 to +3.9) and was superior for changed drug status (+18.2, CI +10.8 to +25.5) and change reasons (+22.3, CI +13.8 to +30.5). Annotating 2,926 Hybrid notes took as long as 778 Gold notes (3.8 times the throughput). Gold+Hybrid (drug F1 0.912) beat Gold-only on seven of eight fields. FP8 and NVFP4 cut model size from 50.31 GB to 27.03 and 16.62 GB and raised throughput 1.5 and 2.1 times. FP8 was non-inferior to BF16 on seven of eight fields; NVFP4 on four. Expert-reviewed LLM pre-annotation matched manual annotation at equal size, improved context-dependent fields and sped annotation. More data improved the extraction fields but not changed drug status or change reasons beyond Hybrid-only. FP8 preserved quality within the margin, whereas NVFP4 lost accuracy on change reasons. The main limitation is the small Gold test set (256 notes); larger independent sets are needed.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp8, quantization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Deepali Kulkarni, Amey Girdhari, Padmagirisan Sai Subramanian, Mayowa Oyesanya, Leslie Way, Sarah Davison
- 发布：2026-12-01；更新：2026-12-02
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
