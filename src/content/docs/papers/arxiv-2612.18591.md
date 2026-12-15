---
title: "Bias in Quantized MLLMs: Abstention Shifts and Output Instability"
description: "Multimodal large language models (MLLMs) are increasingly quantized before deployment, yet their bias behavior under post-training quantization remains unclear."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.18591) · [PDF](https://arxiv.org/pdf/2612.18591)

## 一句话摘要

Multimodal large language models (MLLMs) are increasingly quantized before deployment, yet their bias behavior under post-training quantization remains unclear.

## 为什么值得关注

待编辑增强。

## 摘要原文

Multimodal large language models (MLLMs) are increasingly quantized before deployment, yet their bias behavior under post-training quantization remains unclear. We evaluate Qwen3-VL-Instruct across three scales and four quantization settings, with LLaVA-v1.5-7B as a cross-family baseline, on SB-Bench/BBQ-V, UTKFace, and MSCOCO. We find that W4A16 quantization mainly shifts benchmark-defined abstention behavior, measured as UNKNOWN-selection on ambiguous SB-Bench/BBQ-V questions, rather than stereotype direction: unbiased-answer rates vary widely, while stereotype-direction confidence intervals mostly include zero. The key risk is output collapse, especially for small models such as 2B-AWQ, which can make aggregate bias scores misleading. These results motivate reporting abstention, invalid outputs, stereotype direction, demographic accuracy, and generation quality together.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Satya Uday Sanku, Zaima Zarnaz, Ian Cody Koratsky, Kunwoo Park, Seungbae Kim
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
