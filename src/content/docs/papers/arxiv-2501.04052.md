---
title: "RaZeR: Pushing the Limits of NVFP4 Quantization with Redundant Zero Remapping"
description: "The recently introduced 4-bit format, NVFP4, demonstrates remarkable performance and memory benefits for quantized large language model (LLM) inference."
---

**评分：53/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2501.04052) · [PDF](https://arxiv.org/pdf/2501.04052)

## 一句话摘要

The recently introduced 4-bit format, NVFP4, demonstrates remarkable performance and memory benefits for quantized large language model (LLM) inference.

## 为什么值得关注

待编辑增强。

## 摘要原文

The recently introduced 4-bit format, NVFP4, demonstrates remarkable performance and memory benefits for quantized large language model (LLM) inference. However, we observe two types of redundancy in NVFP4 encoding: (1) The FP4 element format naturally exposes an unused quantization value due to its sign-magnitude representation that contains both positive and negative zeros. (2) The FP8 block scaling factor has an unused sign bit because it is always positive. Additionally, we find that LLM weights are more tolerant to a lower-precision block scaling factor. Based on these observations, we propose Redundant Zero Remapping (RaZeR), an enhanced numerical format that pushes the limits of NVFP4 for more accurate LLM quantization under the same memory footprint. RaZeR leverages the redundant bits of the block scaling factor to adaptively remap the redundant FP4 zero to additional quantization values with improved accuracy. To demonstrate the practicality of RaZeR, we design efficient GPU kernels for RaZeR-quantized LLM inference and propose novel hardware to natively support this. Extensive experiments validate RaZeR's superior performance for 4-bit LLM quantization. For example, relative to native NVFP4, RaZeR reduces the average perplexity loss by 34.6% and 31.2% under weight-only and weight-activation quantization, respectively. Our work presents a promising direction for designing accurate and efficient low-precision numerics on future hardware platforms. Our code is publicly available at https://github.com/abdelfattah-lab/NVFP4-RaZeR.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 22 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp4, fp8, quantization, quantized
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Yuzong Chen, Xilai Dai, Jake Hyun, Chi-Chih Chang, Wonsuk Jang, Yuheng Wu, Thierry Tambe, Jae-sun Seo, Mohamed S. Abdelfattah
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/abdelfattah-lab/NVFP4-RaZeR](https://github.com/abdelfattah-lab/NVFP4-RaZeR)
- 阅读深度：metadata
