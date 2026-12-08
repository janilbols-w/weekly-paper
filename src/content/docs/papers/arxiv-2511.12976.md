---
title: "MCAQ-YOLO: Morphological Complexity-Aware Quantization for Efficient Object Detection with Curriculum Learning"
description: "Most neural network quantization methods apply uniform precision across spatial regions, despite substantial variation in visual structure and texture."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2511.12976) · [PDF](https://arxiv.org/pdf/2511.12976)

## 一句话摘要

Most neural network quantization methods apply uniform precision across spatial regions, despite substantial variation in visual structure and texture.

## 为什么值得关注

待编辑增强。

## 摘要原文

Most neural network quantization methods apply uniform precision across spatial regions, despite substantial variation in visual structure and texture. This paper introduces MCAQ-YOLO, a framework for tile-wise spatial mixed-precision quantization in object detectors. Five morphological descriptors -- fractal dimension, texture entropy, gradient variance, edge density, and contour complexity -- guide a learned spatial bit-allocation policy over level-specific backbone grids. A curriculum combines progressively broader sample admission with a bounded precision-interpolation schedule that transitions smoothly toward the target bit budget. On the construction safety equipment (CSE) benchmark, MCAQ-YOLO achieves 85.6% mAP@0.5 with 4-bit weights and a policy mean of 4.2 bits, improving on uniform 4-bit quantization by 3.5 percentage points and reducing serialized model size by 7.6x relative to FP32. In deployment benchmarks on CSE, MCAQ-YOLO reaches approximately 127 FPS with online per-frame morphology analysis and 151 FPS when reusing precomputed image-specific bit maps for static or repeated scenes. Evaluation on COCO 2017 and Pascal VOC 2012 yields mAP@0.5 gains of 2.9 and 2.3 percentage points, respectively. Executable controls and diagnostic tooling are provided with the public reference implementation to support reproducible evaluation of precision dynamics and spatial placement.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 8 |
| reproducibility | 3 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yoonjae Seo, Ermal Elbasani, Jaehong Lee
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
