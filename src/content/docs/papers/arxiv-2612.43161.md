---
title: "BitAllot: Output-Aware Bit Allotment for Efficient Bit-Serial DNN Acceleration"
description: "Bit-serial accelerators exploit the bit-level sparsity of quantized weights in deep neural networks by skipping zero-bit computations."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.43161) · [PDF](https://arxiv.org/pdf/2612.43161)

## 一句话摘要

Bit-serial accelerators exploit the bit-level sparsity of quantized weights in deep neural networks by skipping zero-bit computations.

## 为什么值得关注

待编辑增强。

## 摘要原文

Bit-serial accelerators exploit the bit-level sparsity of quantized weights in deep neural networks by skipping zero-bit computations. However, irregular non-zero bit counts cause workload imbalance across a processing element (PE) array and limit speed-up. To balance the workload, prior work bounds the number of power-of-two terms, but typically either prunes terms regardless of their effect on the output or relies on costly retraining. We propose BitAllot, an algorithm-hardware co-design that allots a shared budget of terms within each weight group. Without retraining, BitAllot selects terms to minimize layer output error and completes within minutes on a single GPU. Its bit-serial accelerator accepts the budget as a run-time parameter, with all PEs spending the same number of cycles on every group. Experimental results show that BitAllot speeds up zero-bit-skipping bit-serial execution by 2.4$\times$ to 3.2$\times$ with at most 1 percentage point of accuracy loss. A 12 nm post-layout implementation achieves 14.1 TOPS/W and 1352 GOPS/mm$^2$ at 0.70 V and 600 MHz, 1.2$\times$ to 7.8$\times$ and 1.2$\times$ to 13.1$\times$ those of state-of-the-art bit-serial accelerators, respectively.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: sparsity
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ang Li, Chang Gao
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
