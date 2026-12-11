---
title: "Residual-Aware Sparsification and Pruning: Protecting Principal Subspaces During Sparsification or Pruning"
description: "Linear layers account for much of the parameter count and memory traffic in large language models (LLMs)."
---

**评分：56/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.12340) · [PDF](https://arxiv.org/pdf/2612.12340)

## 一句话摘要

Linear layers account for much of the parameter count and memory traffic in large language models (LLMs).

## 为什么值得关注

待编辑增强。

## 摘要原文

Linear layers account for much of the parameter count and memory traffic in large language models (LLMs). Pruning and activation sparsity methods reduce these costs, but channel-level masks can disrupt dominant singular directions of the original projection. We propose Residual-Aware Sparsification and Pruning (RASP), a training-free wrapper that protects a low-rank principal component and confines sparsification to the residual. For each targeted weight matrix W = Lr + Rr, RASP replaces direct masking WM with Lr + RrM. The resulting linear approximation error is bounded by the residual singular-value tail, providing an explicit rank-controlled trade-off. At 50% equivalent sparsity, RASP improves average generation scores by up to 7.33 points over GRIFFIN, 7.93 over WANDA, and 2.10 over TEAL across the evaluated Llama and Gemma models. On Gemma 2 9B IT, TEAL+RASP also exceeds dense inference on four individual generation benchmarks. A custom sparse kernel combines sparse weight loading with a low-rank correction and reduces latency by ap- proximately 40%-46% relative to the dense baseline in an H100 projection benchmark. Code is available at https://github.com/PrizmalAi/RASP.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 11 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning, sparsity
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Jonathan Pilault, Atah Nuh Mih, Filip Grigorov, Zhan Su
- 发布：2026-12-08；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/PrizmalAi/RASP](https://github.com/PrizmalAi/RASP)
- 阅读深度：metadata
