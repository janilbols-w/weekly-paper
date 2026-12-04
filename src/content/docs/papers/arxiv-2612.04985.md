---
title: "A Survey of Large Language Model Quantization: Representation, Optimization, System, Evaluation, Application and Frontier"
description: "Large language models (LLMs) exhibit increasingly complex reasoning and agentic capabilities, broadening their applicability to diverse real-world tasks."
---

**评分：51/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](http://arxiv.org/abs/2612.04985v1) · [PDF](https://arxiv.org/pdf/2612.04985v1)

## 一句话摘要

Large language models (LLMs) exhibit increasingly complex reasoning and agentic capabilities, broadening their applicability to diverse real-world tasks.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) exhibit increasingly complex reasoning and agentic capabilities, broadening their applicability to diverse real-world tasks. Their increasing model sizes and computational demands of inference make efficient deployment more challenging. Quantization enables efficient deployment by representing model weights and activations at lower numerical precision, but may degrade model quality. Effective quantization therefore requires balancing model quality and resource efficiency for the target hardware and workload. In this survey, we introduce a unified, design-oriented framework that characterizes the LLM quantization design space from three complementary perspectives: representation, optimization, and system. The representation perspective examines what is quantized and how tensors are transformed, partitioned, and encoded into low-bit formats. The optimization perspective investigates how quantization designs are selected or learned, encompassing calibration data, optimization objectives, adjustable variables and solution strategies. The system perspective examines how low-bit representations achieve practical execution efficiency through deployment integration, operator optimization, kernel implementation, and hardware support. By describing each method across all three perspectives, the framework provides a common design law for comparing design choices and assessing their implications for model quality and deployment efficiency. We then review evaluation metrics and benchmarks, discuss practical applications, and highlight challenges and future directions. We hope this survey serves as both a reference for existing quantization methods and a foundation for developing capable, efficient and deployable low-bit LLMs through joint algorithm and system design. The survey repository is available at https://github.com/DUT-General-AI-Lab/Awesome-LLM-Quantization.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 8 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization, quantized
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Haotian Gao, Feng Zhang, Changya Li, Guanghua Yu, Yutong Tian, Xiaotong Zhang, Hong Yu, Han Liu
- 发布：2026-12-03；更新：2026-12-03
- 来源：arXiv；Venue：未确认
- 代码：[https://github.com/DUT-General-AI-Lab/Awesome-LLM-Quantization](https://github.com/DUT-General-AI-Lab/Awesome-LLM-Quantization)
- 阅读深度：metadata
