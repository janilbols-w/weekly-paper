---
title: "QRPE: Taming Quantization Errors via Quantization-guided Relative Prompt Evolution"
description: "Post-training quantization (PTQ) is crucial for efficient LLM deployment but often suffers from activation outliers, leading to significant accuracy degradation."
---

**评分：47/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.44586) · [PDF](https://arxiv.org/pdf/2612.44586)

## 一句话摘要

Post-training quantization (PTQ) is crucial for efficient LLM deployment but often suffers from activation outliers, leading to significant accuracy degradation.

## 为什么值得关注

待编辑增强。

## 摘要原文

Post-training quantization (PTQ) is crucial for efficient LLM deployment but often suffers from activation outliers, leading to significant accuracy degradation. Traditional calibration methods rely on static datasets, which may fail to capture the model's most quantization-sensitive features. In this work, we propose Quantization-guided Relative Prompt Evolution (QRPE), a training-free framework that synthesizes calibration data by optimizing prompts based on quantization feedback. Instead of relying on ground-truth labels, QRPE leverages a relative comparison mechanism: it generates a group of candidate outputs, evaluates their quantization robustness by using quantization loss as a reward signal, and evolves the generation prompt through natural language feedback to favor "quantization-friendly" patterns. Experiments across four model families demonstrate the effectiveness of QRPE. On Qwen3-8B, QRPE improves average accuracy by 1.19 points over GPTQ and 0.62 points over FAQ under INT4 quantization across five commonsense reasoning and scientific knowledge benchmarks. We further show that QRPE generalizes across quantizers with different internal objectives, and that replacing the quantization loss with a random reward underperforms QRPE in every setting we evaluate, supporting the contribution of the reward signal.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 13 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int4, quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Haiyang Xiao, Weiqing Li, Guohua Liu, Yuewei Zhang
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
