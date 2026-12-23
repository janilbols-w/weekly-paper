---
title: "An Efficient Gradient-Aware Error-Bounded Lossy Compressor for Federated Learning"
description: "Deep learning training produces gradients as large as the model at every iteration, and moving these gradients can dominate the training time."
---

**评分：40/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2511.05770) · [PDF](https://arxiv.org/pdf/2511.05770)

## 一句话摘要

Deep learning training produces gradients as large as the model at every iteration, and moving these gradients can dominate the training time.

## 为什么值得关注

待编辑增强。

## 摘要原文

Deep learning training produces gradients as large as the model at every iteration, and moving these gradients can dominate the training time. Error-bounded lossy compressors (EBLCs), which keep every value within a user-specified bound, have proven effective for gradients in federated and distributed training. The compression ratio of an EBLC depends heavily on prediction accuracy, yet most existing predictors were designed for smooth scientific data and are therefore suboptimal for gradients. To improve the compression ratio on gradient data, we propose ZEST, a spatiotemporal prediction scheme that replaces these predictors with ones built on the structure of gradients. Within an iteration, each weight gradient sums outer products of layer inputs and back-propagated errors. As these inputs are strongly correlated, the gradients of fully connected and attention layers often exhibit low effective rank, and the elements of a convolution kernel tend to share a sign. Across iterations, gradient magnitudes and the dominant subspaces of gradient matrices persist. A sign-magnitude predictor, a low-rank predictor, and subspace reuse turn this structure into small residuals. On six workloads, from CNNs to GPT-2 pre-training, ZEST compresses up to 2.76x as much as the best error-bounded or quantization baseline at the same bound and 1.69-7.54x as much at the accuracy of uncompressed training. On one GPU, it compresses at up to 100 GB/s and decompresses at up to 201 GB/s.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distributed training
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Zhijing Ye, Sheng Di, Jiamin Wang, Zhiqing Zhong, Zhaorui Zhang, Xiaodong Yu
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
