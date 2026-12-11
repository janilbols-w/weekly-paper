---
title: "FR-FP4: Designing a Fault-Resilient FP4 Quantization for LLMs"
description: "The rapid deployment of Large Language Models (LLMs) in safety-critical applications places stringent demands on memory efficiency, energy consumption, and reliability."
---

**评分：54/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.15379) · [PDF](https://arxiv.org/pdf/2612.15379)

## 一句话摘要

The rapid deployment of Large Language Models (LLMs) in safety-critical applications places stringent demands on memory efficiency, energy consumption, and reliability.

## 为什么值得关注

待编辑增强。

## 摘要原文

The rapid deployment of Large Language Models (LLMs) in safety-critical applications places stringent demands on memory efficiency, energy consumption, and reliability. Low-precision quantization, particularly 4-bit floating-point (FP4) formats, has emerged as an effective approach for reducing memory and computational costs while maintaining high model accuracy. However, the fault resilience of FP4-quantized LLMs remains largely unexplored. Existing mitigation techniques, such as Error-Correcting Codes (ECCs), incur substantial storage and energy overheads that diminish the benefits of FP4 quantization. In this work, we perform systematic bit-flip fault injection experiments on models quantized using different FP4 quantization schemes to characterize their fault sensitivity. Guided by these findings, we propose FR-FP4, a fault-tolerant FP4 quantization format that balances model accuracy, numerical fidelity, and fault resilience. Our results demonstrate that FR-FP4 effectively mitigates the impact of hardware faults without compromising the efficiency gains of low-precision quantization. Under faults affecting 3% of scale values, models quantized using FR-FP4 achieve up to a $1.39\times$ lower $R_{ppl}$ than models quantized using FP4 with only E4M3 scales on LLaMA-3.1-8B. When faults affect 3% of the weights, FR-FP4 achieves a $3.96\times$ lower $R_{ppl}$ than NVFP4 on LLaMA-3.1-8B.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 24 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp4, quantization, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Swastik Bhattacharya, Dipali Jain, Amisha Srivastava, Shamik Kundu, Sanjay Das, Samit Shahnawaz Miftah, Arnab Raha, Kanad Basu
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
