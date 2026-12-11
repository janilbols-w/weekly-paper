---
title: "Spartan: An IO-Aware Block-Sparse Kernel for Transformer MLP Inference on A100 and H100"
description: "Sparse weight matrices can reduce the cost of a transformer's MLP, which holds most of the model's weights."
---

**评分：47/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.12081) · [PDF](https://arxiv.org/pdf/2612.12081)

## 一句话摘要

Sparse weight matrices can reduce the cost of a transformer's MLP, which holds most of the model's weights.

## 为什么值得关注

待编辑增强。

## 摘要原文

Sparse weight matrices can reduce the cost of a transformer's MLP, which holds most of the model's weights. However, a dense kernel still stores, reads, and multiplies every zero, so a sparse model runs no faster than the dense original. We present Spartan, an IO-aware block-sparse matrix-multiplication kernel in Triton for SwiGLU MLPs that packs kept blocks contiguously so memory traffic scales with kept weights, and fuses the gate, up, and activation into one launch. Evaluated on A100 and H100 GPUs against dense cuBLAS, NVIDIA's 2:4 sparse kernel (cuSPARSELt), and a reduced-width dense MLP, Spartan lifts Qwen3-8B batch-1 decode throughput by 21-40% on an H100 and 33-57% on an A100 at 50-80% MLP sparsity while cutting memory by up to half. In decode it beats NVIDIA 2:4 and matches the reduced-width MLP. On compute-bound prefill products it beats dense from 50% sparsity (most strongly at block size 128) while trailing the reduced-width MLP, and in equal-budget 50% accuracy recovery on Qwen3-1.7B both 2:4 and whole-neuron pruning remain ahead.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning, sparsity
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Nadim Isaac, Nikhil Raman
- 发布：2026-12-07；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/nadimisaac/spartan](https://github.com/nadimisaac/spartan)
- 阅读深度：metadata
