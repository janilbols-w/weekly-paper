---
title: "EdgeEnergyBench Technical Report: Power-Trace Alignment and Energy-Efficiency Analysis for Heterogeneous Mobile SoCs"
description: "On-device AI is increasingly deployed on battery and thermal-constrained mobile systems, making energy efficiency a first order concern."
---

**评分：45/100** · AI 基础设施 > 训练与数据中心基础设施 > 能耗、成本与散热

[论文原文](https://arxiv.org/abs/2612.13725) · [PDF](https://arxiv.org/pdf/2612.13725)

## 一句话摘要

On-device AI is increasingly deployed on battery and thermal-constrained mobile systems, making energy efficiency a first order concern.

## 为什么值得关注

待编辑增强。

## 摘要原文

On-device AI is increasingly deployed on battery and thermal-constrained mobile systems, making energy efficiency a first order concern. Existing benchmarks report latency, throughput, or aggregate energy, but they offer limited support for explaining why one framework-backend-device deployment consumes less energy than another. We present EdgeEnergyBench, an explainable energy benchmark for on-device AI, together with EEProfiler, a measurement tool for external power-system trace alignment and accelerator-side Performance Monitoring Counter (PMC)/kernel collection on heterogeneous mobile SoCs. This benchmark-plus-tool combination standardizes deployment-level comparison across representative vision, audio, and LLM workloads while providing the low-level evidence needed for diagnosis. Across three mobile/edge platforms and mainstream inference frameworks, we show that deployment energy cost is highly configuration-specific: mature accelerator paths can offer large reductions,but backend maturity, kernel coverage, quantization choices,and DVFS policy strongly shape the final operating point.The synchronized traces then serve as demonstrations of explainability, exposing stage-dependent LLM quantization and DVFS behavior as well as kernel hotspots that can guide compiler and runtime optimization.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 13 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: energy efficiency
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Huan Yang, Yudong Zhao, Kangqi Wei, Yu Mao, Deyu Zhang
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
