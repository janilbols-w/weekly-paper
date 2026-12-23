---
title: "Amortized Quantum Layer Training for Language Models"
description: "The integration of quantum computing with large language models has been gaining significant research interest."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.31419) · [PDF](https://arxiv.org/pdf/2612.31419)

## 一句话摘要

The integration of quantum computing with large language models has been gaining significant research interest.

## 为什么值得关注

待编辑增强。

## 摘要原文

The integration of quantum computing with large language models has been gaining significant research interest. Recent studies have shown that replacing linear projection layers in LLM components with parameterized quantum circuits results in similar accuracy to classical LLMs while reducing the number of parameters. Yet existing work focuses on accuracy, and there is insufficient work on training cost, such as running circuits per token, which limits scaling as models and token counts grow. This work introduces a method that builds each quantum layer's matrix once per training step and reuses it for every token. Against TorchQuantum running the circuit once per token, our method speeds up the forward pass of a quantum layer by 25x at 4,096 tokens per step and 77x at 65,536 tokens. Building the matrix once contributes 1.2x and 13.3x of these speedups, and our engine the rest. With the baselines building the matrix once as well, our method still makes the training step 6.2x faster than TorchQuantum and 12.9x faster than PennyLane, and each added layer 38.9x and 84.7x cheaper, while maintaining output within a 1.5x10^-7 difference from baseline methods. At twelve qubits, our method also needs over 4x less GPU memory than both baselines.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Keun Jun Park, Hangyeol Park
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
