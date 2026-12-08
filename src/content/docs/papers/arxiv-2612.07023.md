---
title: "Assess, Then Answer: Limiting Over-Refusal in Multilingual Safety Self-Distillation"
description: "Despite substantial progress in safety alignment, the safety behaviour of language models remains strongly language-dependent."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.07023) · [PDF](https://arxiv.org/pdf/2612.07023)

## 一句话摘要

Despite substantial progress in safety alignment, the safety behaviour of language models remains strongly language-dependent.

## 为什么值得关注

待编辑增强。

## 摘要原文

Despite substantial progress in safety alignment, the safety behaviour of language models remains strongly language-dependent. Given the scarcity of safety supervision in many languages, we study how to transfer safety behaviour from English while limiting over-refusal. In our main experiments, standard multilingual self-distillation reduces harmful compliance but increases refusals of benign requests. We introduce Assess-Then-Answer (ATA), which separates safety assessment from response generation. A frozen model assesses each request with access to its English translation and produces guidance on whether to answer and what a safe response can include. The same model uses this guidance to score student-generated responses during distillation. The student receives only the target-language request. Across four evaluation languages, ATA reduces full refusals of benign requests relative to standard self-distillation on all three backbones, with varying effects on attack success. On Qwen3.5 and Ministral, ATA also achieves lower attack success and over-refusal rates and higher MMMLU accuracy than translated SFT and DPO. In a separate setting with six Indic languages, ATA lowers attack success relative to standard self-distillation on two of the three backbones. Ablations on Ministral show that the two-stage teacher with full guidance lowers attack success relative to both single-stage and decision-only variants, with higher over-refusal.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Maxim Iziumov, Rinat Mullakhmetov, Valentin Malykh, Ivan Titov
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
