---
title: "Enhancing RT-DETR Efficiency with Mixture of Experts Approach and Matrix Decomposition"
description: "In real-time object detection, convolutional neural networks (CNNs) have traditionally dominated the field."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > MoE 路由与专家优化

[论文原文](https://arxiv.org/abs/2612.20065) · [PDF](https://arxiv.org/pdf/2612.20065)

## 一句话摘要

In real-time object detection, convolutional neural networks (CNNs) have traditionally dominated the field.

## 为什么值得关注

待编辑增强。

## 摘要原文

In real-time object detection, convolutional neural networks (CNNs) have traditionally dominated the field. Recently, however, RT-DETR - a transformer-based object detection model - has emerged as a competitor to the CNN-based YOLO series by tackling limitations introduced by non-maximum suppression (NMS) in YOLO. Despite its strong potential, RT-DETR requires extensive runtime optimizations, such as conversion to a TensorRT environment, to achieve competitive processing speeds. Additionally, RT-DETR's scaling approach focuses solely on adjustments within the decoder stage. In this paper, we propose a novel enhancement by integrating Mixture of Experts (MoE) and matrix decomposition techniques into RT-DETR's encoder stage. This enhanced encoder significantly reduces computational complexity while preserving accuracy. Our model achieves a 50% reduction in FLOPs of encoder for a 640x640 input size, with only a minimal 0.4% drop in average precision (AP) on the COCO dataset, compared to the original RT-DETR. The official implementation code of our method is available at https://github.com/quoccuonglqd/RT-DETR

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: mixture of experts
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Thanh-Thien Nguyen, Quoc-Cuong Nguyen, Duc-Lung Vu
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/quoccuonglqd/RT-DETR](https://github.com/quoccuonglqd/RT-DETR)
- 阅读深度：metadata
