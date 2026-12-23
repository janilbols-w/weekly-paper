---
title: "QADA: Quality-Aware Data Augmentation for Verilog Code Generation"
description: "Large language models have shown promising capabilities in Verilog code generation, but their performance remains limited by training-data quality."
---

**评分：38/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](https://arxiv.org/abs/2612.33301) · [PDF](https://arxiv.org/pdf/2612.33301)

## 一句话摘要

Large language models have shown promising capabilities in Verilog code generation, but their performance remains limited by training-data quality.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models have shown promising capabilities in Verilog code generation, but their performance remains limited by training-data quality. Functionally equivalent RTL implementations are not equally valuable as training examples: different RTL structures can produce substantially different hardware after synthesis. Existing Verilog corpora and augmentation methods largely overlook this distinction, focusing on functional correctness and corpus scale without considering implementation quality. We present QADA, a quality-aware data augmentation framework that uses post-synthesis quality as an explicit signal for RTL training-data construction. QADA generates structurally diverse implementations through rule-guided e-graph rewriting, validates them against their original designs, and retains variants with favorable synthesis outcomes. On RTLLM v2.0, QADA improves Functional Pass@10 from 25.93% with the size-matched duplication control to 42.26%, surpassing the strongest prior-work-inspired augmentation baseline at 35.50%. On the six jointly synthesis-evaluable tasks, the QADA-trained model produces the most valid candidates on every task and achieves the lowest average ADP on five of them. These results show that synthesis feedback provides a useful data-construction signal beyond functional correctness and corpus scale alone.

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

- taxonomy keywords: code generation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Kexin Chen, Yi Liu, Dongsheng Zuo, Xuhang Wang, Qiang Xu, Gang Chen
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
