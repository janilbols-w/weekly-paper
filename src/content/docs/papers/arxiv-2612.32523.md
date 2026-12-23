---
title: "Evaluating the Resilience of Quantized DNN Models under Microscaling Data Formats"
description: "Microscaling (MX) data format is an emerging quantized precision representation in deep neural networks (DNNs) through block-wise shared scaling and low-bit element representations."
---

**评分：56/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.32523) · [PDF](https://arxiv.org/pdf/2612.32523)

## 一句话摘要

Microscaling (MX) data format is an emerging quantized precision representation in deep neural networks (DNNs) through block-wise shared scaling and low-bit element representations.

## 为什么值得关注

待编辑增强。

## 摘要原文

Microscaling (MX) data format is an emerging quantized precision representation in deep neural networks (DNNs) through block-wise shared scaling and low-bit element representations. While demonstrated to reduce memory and computation cost of DNNs, there is little study on the impact of soft errors on MX-quantized models. In this paper, we present MXEI, a soft error evaluation framework that enables systematic fault injection and resilience analysis for DNN models quantized with MX data formats. Using MXEI, we conduct large-scale bit flip fault injection experiments across six MX formats and twenty-one models spanning image classification, semantic segmentation, object detection, natural language understanding, and large language model workloads. Our results show that soft error resilience is strongly dependent on the numerical format. While MXFP8 can exhibit substantial degradation under increasing bit error rates, MXFP6 and MXINT8 consistently provide significantly stronger resilience than conventional FP16, BF16, and FP8 formats while maintaining competitive error-free performance. We further observe that numerical format has a stronger impact on resilience than model scale for the evaluated LLMs, and that component-level sensitivity becomes pronounced under vulnerable formats such as MXFP8. These findings demonstrate that numerical format selection is an important design dimension for jointly improving efficiency and reliability in quantized AI systems.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 24 |
| novelty | 5 |
| rigor | 13 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp8, microscaling, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jinghao Wen, Ruixuan Wang, Xianglong Yu, Xun Jiao
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
