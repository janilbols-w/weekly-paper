---
title: "CMPQ: Compensatory Quantization via Input-Aware Hessian Damping"
description: "As large language models (LLMs) scale, post-training weight quantization (PTQ) has become a standard tool for deploying them on commodity hardware with little loss in quality."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2611.39190) · [PDF](https://arxiv.org/pdf/2611.39190)

## 一句话摘要

As large language models (LLMs) scale, post-training weight quantization (PTQ) has become a standard tool for deploying them on commodity hardware with little loss in quality.

## 为什么值得关注

待编辑增强。

## 摘要原文

As large language models (LLMs) scale, post-training weight quantization (PTQ) has become a standard tool for deploying them on commodity hardware with little loss in quality. However, existing quantization solvers such as GPTQ calibrate each weight matrix against a corrupted signal: the calibration input observed at any deep layer is the output of the cumulative quantized chain, not a clean full-precision reference. We propose CMPQ (Compensatory Quantization), which reframes the corruption as evidence about which input directions have become unreliable and tells the solver to stop spending its compensation budget on them. CMPQ measures the divergence between the quantized and full-precision input and uses it to reshape the curvature that GPTQ already relies on, redirecting compensation onto weights attached to clean input subspaces and cutting the propagation path of upstream noise. On the Qwen3 family at three sizes (4B / 8B / 14B), CMPQ improves over GPTQ and is competitive with GPTAQ at 3-bit; at 2-bit, where GPTQ and AWQ collapse to near-random accuracy, it outperforms all baselines.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Deng Pan, Grigorii Khvatskii, Xiaobao Huang, Peiyu Li, Shangqian Gao, Ting Hua, Nitesh V. Chawla
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
