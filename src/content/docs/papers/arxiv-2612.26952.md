---
title: "Not All Dot Products Are Equal: The Hidden MMA Arithmetic Design Space Drives Cross-Architecture LLM Inference Gaps"
description: "The same large language model (LLM), quantized to the same Microscaling (MX) floating-point format, produces different inference results on NVIDIA Hopper and Blackwell GPUs."
---

**评分：51/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.26952) · [PDF](https://arxiv.org/pdf/2612.26952)

## 一句话摘要

The same large language model (LLM), quantized to the same Microscaling (MX) floating-point format, produces different inference results on NVIDIA Hopper and Blackwell GPUs.

## 为什么值得关注

待编辑增强。

## 摘要原文

The same large language model (LLM), quantized to the same Microscaling (MX) floating-point format, produces different inference results on NVIDIA Hopper and Blackwell GPUs. Using cross-architecture emulation, we demonstrate that the matrix multiply-accumulate (MMA) accumulation microarchitecture alone (all left as implementation-defined in the Open Compute Project (OCP) MX specification) is the sole source of these deterministic inference score discrepancies. Emulated MMA configurations on different physical GPUs produce bit-exact log-probabilities matching native execution across all evaluated LLM benchmarks. Low-precision inference results are therefore not reproducible across GPU platforms unless the MMA accumulation microarchitecture is specified. To isolate and characterize this effect, we construct a bit-accurate MMA emulation framework that reproduces the internal accumulation arithmetic of commercial MMA units on CUDA cores and integrates directly into the vLLM inference pipeline, enabling end-to-end evaluation of both language and vision-language models under arbitrary accumulation configurations. A sweep of the accumulation design space across FP8, MXFP4, and NVFP4 formats reveals that the model's iso-accuracy threshold lies well below commercially deployed precision levels. Hardware synthesis confirms that Pareto-optimal configurations within the iso-accuracy region yield 18.6-20.4% lower area and 16.3-16.7% lower energy relative to commercially deployed configurations. These results provide empirical grounds for standardizing MMA accumulation semantics in the OCP MX specification and offer concrete design-point targets for future low-precision MMA implementations. We release the emulation framework and evaluation infrastructure as open source (https://github.com/IDSLab-SKKU/NADPE) to enable reproducible cross-platform inference evaluation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 9 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp8, microscaling, quantized
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Jongyeop Kim, Chaeyeon Kim, Jeongwoo Park
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/IDSLab-SKKU/NADPE](https://github.com/IDSLab-SKKU/NADPE)
- 阅读深度：metadata
