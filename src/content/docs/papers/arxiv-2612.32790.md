---
title: "TIDE: Temporal Intervention-Guided Disentangled Evidence Distillation for Offensive Video Understanding"
description: "Offensive evidence in videos is often sparse and distributed across visual content, speech, and on-screen text."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.32790) · [PDF](https://arxiv.org/pdf/2612.32790)

## 一句话摘要

Offensive evidence in videos is often sparse and distributed across visual content, speech, and on-screen text.

## 为什么值得关注

待编辑增强。

## 摘要原文

Offensive evidence in videos is often sparse and distributed across visual content, speech, and on-screen text. Large vision-language models (VLMs) integrate these cues, but applying them to every segment is costly. Existing rationale distillation typically transfers a single explanation, entangling perception, background knowledge, and decision reasoning. We introduce TIDE (Temporal Intervention-Guided Disentangled Evidence Distillation), a framework for compact, segment-level offensive-video understanding. TIDE decomposes teacher supervision into perception, knowledge grounding, and joint reasoning, learned through distinct prompts and targets by one shared student VLM. Matched counterfactual objectives encourage each stage to respond to the removal of its supporting evidence or upstream traces. TIDE selects and weights teacher rationales by temporal IoU, label consistency, and evidence specificity, filtering out those below the quality threshold. Across three benchmarks and three compact VLM backbones, TIDE consistently improves over student zero-shot inference, label-only fine-tuning, and monolithic rationale distillation, with particularly strong gains in temporal localization.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yujia Hu, Zeyu Fu, Rui Cao, Roy Ka-Wei Lee
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
