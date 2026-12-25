---
title: "Spartan: An IO-Aware Block-Sparse Kernel for Transformer MLP Inference on A100 and H100"
description: "Sparse weight matrices can reduce the cost of a transformer's multi-layer perceptron (MLP), which accounts for most of the parameters in the models we study."
---

**评分：49/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.12081) · [PDF](https://arxiv.org/pdf/2612.12081)

## 一句话摘要

Sparse weight matrices can reduce the cost of a transformer's multi-layer perceptron (MLP), which accounts for most of the parameters in the models we study.

## 为什么值得关注

待编辑增强。

## 摘要原文

Sparse weight matrices can reduce the cost of a transformer's multi-layer perceptron (MLP), which accounts for most of the parameters in the models we study. However, zeroing weights alone does not make the model faster, because dense kernels still process the zeroed weights. We present Spartan, an IO-aware block-sparse matrix-multiplication kernel in Triton for Swish-Gated Linear Unit (SwiGLU) MLPs. Spartan packs retained weight blocks contiguously, skips pruned blocks, and fuses the gate and up projections, SiLU activation, and element-wise multiplication into a single kernel launch. Relative to a dense MLP baseline, Spartan improves Qwen3-8B batch-1 decode throughput by 21-40% on an H100 and 33-57% on an A100 at 50-80% MLP sparsity, while reducing peak GPU memory use by up to 53%. At 50% sparsity, it is faster than NVIDIA's 2:4 sparse method on the tested batch-1 decode projections. For the tested prefill matrix multiplications with block sizes 64 and 128, Spartan is faster than the full-width dense baseline at 50% and 80% sparsity, but slower than the reduced-width dense MLP. However, in a separate equal-budget Qwen3-1.7B accuracy experiment at 50% sparsity, 2:4 and whole-neuron pruning achieve lower WikiText-2 perplexity than block pruning after 8M recovery tokens.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 11 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning, sparsity
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Nadim Isaac, Nikhil Raman
- 发布：2026-12-07；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/nadimisaac/spartan](https://github.com/nadimisaac/spartan)
- 阅读深度：metadata
