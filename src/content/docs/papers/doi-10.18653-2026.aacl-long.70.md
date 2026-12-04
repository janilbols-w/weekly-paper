---
title: "Less Random, More Incoherent: Greedy Hadamard Alignment for LLM Quantization"
description: "Hadamard preprocessing is widely used in large language model (LLM) quantization to reduce activation coherence and suppress peaks."
---

**评分：47/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.01389) · [PDF](https://arxiv.org/pdf/2612.01389)

## 一句话摘要

Hadamard preprocessing is widely used in large language model (LLM) quantization to reduce activation coherence and suppress peaks.

## 为什么值得关注

待编辑增强。

## 摘要原文

Hadamard preprocessing is widely used in large language model (LLM) quantization to reduce activation coherence and suppress peaks. Existing methods typically rely on random sign flips before the Hadamard transform, which do not use information from the target data distribution. We propose Greedy Hadamard Alignment (GHA), a simple training-free method to build a signed-permutation preconditioner from calibration data. GHA uses a pooled representative activation, a greedy search over flat targets, and an efficient alignment step that is analytically optimal once the target is fixed. We also study when one shared GHA preconditioner can transfer across LLM activations. GHA works best when activations are directionally aligned and stable across calibration sources. Overall, GHA improves post-quantization model quality over randomized Hadamard baselines, with the strongest gains in KV-cache quantization, more moderate gains for hidden states, and little compute overhead during inference.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 6 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Yun Ye, Zhaoqi Wu, Xueshu Wang, Cong Zhang, Zhonghua Sun, Yongbo Zhu, Beryl Xu
- 发布：2026-12-01；更新：2026-12-02
- 来源：arXiv RSS；Venue：Proceedings of AACL-IJCNLP 2026 (Volume 1: Long Papers), pp. 1526-1540
- 代码：[https://github.com/intel-samples/AACL-2026-Greedy-Hadamard-Alignment-Quantization](https://github.com/intel-samples/AACL-2026-Greedy-Hadamard-Alignment-Quantization)
- 阅读深度：metadata
