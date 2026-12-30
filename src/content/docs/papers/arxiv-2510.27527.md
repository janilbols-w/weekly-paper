---
title: "TetraJet-v2: Accurate NVFP4 Training for Large Language Models with Oscillation Suppression and Outlier Control"
description: "Large Language Model (LLM) training is prohibitively expensive, driving interest in low-precision fully quantized training (FQT)."
---

**评分：51/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2510.27527) · [PDF](https://arxiv.org/pdf/2510.27527)

## 一句话摘要

Large Language Model (LLM) training is prohibitively expensive, driving interest in low-precision fully quantized training (FQT).

## 为什么值得关注

待编辑增强。

## 摘要原文

Large Language Model (LLM) training is prohibitively expensive, driving interest in low-precision fully quantized training (FQT). While 4-bit formats like NVFP4 offer substantial efficiency gains, achieving near-lossless training at 4-bit remains challenging. We introduce TetraJet-v2, an end-to-end 4-bit FQT method that leverages NVFP4 for activations, weights, and gradients in all linear layers. We identify two critical issues hindering low-precision LLM training: weight oscillation and outliers. To address them, we propose: 1) an unbiased double-block quantization method for NVFP4 linear layers with practically optimal convergence in LLM training, 2) OsciReset, the first effective algorithm to suppress LLMs' weight oscillation bottleneck, and 3) OutControl, a mixed-precision algorithm to retain outlier accuracy. TetraJet-v2 outperforms prior methods on FP4 pre-training for LLMs across models up to 370M parameters trained up to 212B tokens, reducing the performance gap to BF16 by an average of 51.3% while enabling 1.67x end-to-end speedup over FP8 for Transformer layers. The code is available at https://github.com/thu-ml/TetraJet-v2-NVFP4Training.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 8 |
| rigor | 5 |
| practical impact | 10 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp4, fp8, quantization, quantized
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Yuxiang Chen, Yifan Liu, Xiaoming Xu, Pengle Zhang, Michael Beyer, Martin Rapp, Jun Zhu, Jianfei Chen
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/thu-ml/TetraJet-v2-NVFP4Training](https://github.com/thu-ml/TetraJet-v2-NVFP4Training)
- 阅读深度：metadata
