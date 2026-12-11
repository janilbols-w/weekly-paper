---
title: "ASIQ: Adaptive-Scale Integer Quantization and FeFET-RRAM Computing-in-Memory Co-Design for Accurate Low-Bit Transformer Inference"
description: "Analog computing-in-memory (CIM) offers a promising route to energy-efficient Transformer inference through massively parallel in situ computation."
---

**评分：46/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](http://arxiv.org/abs/2612.16186v1) · [PDF](https://arxiv.org/pdf/2612.16186v1)

## 一句话摘要

Analog computing-in-memory (CIM) offers a promising route to energy-efficient Transformer inference through massively parallel in situ computation.

## 为什么值得关注

待编辑增强。

## 摘要原文

Analog computing-in-memory (CIM) offers a promising route to energy-efficient Transformer inference through massively parallel in situ computation. However, under array-wise low-bit uniform quantization, sparse weight outliers can limit the resolution available to densely clustered small-magnitude weights. Increasing integer precision typically requires finer RRAM conductance control or additional bit-sliced cells, imposing stricter device requirements or greater hardware overhead. Although fine-grained group-wise quantization improves local resolution, it can fragment analog accumulation and incur scale-dependent peripheral overhead, compromising the efficiency benefits of CIM. We propose Adaptive-Scale Integer Quantization (ASIQ), a CIM-friendly quantization scheme that combines low-bit integer mantissas with discrete adaptive scales. We introduce a 1FeFET-1RRAM cell that stores scale levels in FeFET threshold-voltage states and mantissas in RRAM conductance states, limiting the RRAM precision requirement to low-bit mantissa storage. Threshold-selective cumulative readout and local shift accumulation support per-weight scales within a shared array. We evaluate ASIQ across 28 models spanning vision, language, and multimodal tasks. Under a 5-bit weight budget, ASIQ reduces $L_2$ quantization error by 24.5% on ViT-Base and 28.4% on Qwen2.5-7B relative to INT5, and lowers Qwen3-8B C4 perplexity from 16.09 to 13.38. Evaluations incorporating CIM simulators and measured FeFET characteristics show improved tolerance to RRAM conductance variation and limited on/off ratios.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Wenshuai Yao, Wenyong Zhou, Zhiyuan Ning, Runteng Zhu, Yizhe Chen, Yuannuo Feng, Yuang Ma, Hanyong Shao, Ru Huang, Kechao Tang
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
