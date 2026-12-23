---
title: "DECO: Closing the Gap Between Sparse MoE and Dense at Equal Total Parameters"
description: "While sparse Mixture-of-Experts (MoE) scales model capacity without proportionally increasing computation, its massive total parameter footprint creates significant storage and memory-access bottlenecks, which hinder efficient edge-device deployment that simultaneously requires high performance, low computational cost, and small storage overhead."
---

**评分：48/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2605.10933) · [PDF](https://arxiv.org/pdf/2605.10933)

## 一句话摘要

While sparse Mixture-of-Experts (MoE) scales model capacity without proportionally increasing computation, its massive total parameter footprint creates significant storage and memory-access bottlenecks, which hinder efficient edge-device deployment that simultaneously requires high performance, low computational cost, and small storage overhead.

## 为什么值得关注

待编辑增强。

## 摘要原文

While sparse Mixture-of-Experts (MoE) scales model capacity without proportionally increasing computation, its massive total parameter footprint creates significant storage and memory-access bottlenecks, which hinder efficient edge-device deployment that simultaneously requires high performance, low computational cost, and small storage overhead. To achieve these properties, we present DECO, a DEnse-COmpetitive sparse MoE architecture that closes the gap between existing MoE designs and dense Transformers, under a matched total parameter budget and an identical number of training tokens. We argue that this gap is not an inherent cost of sparsity but an artifact of how existing designs enforce it: some impose a hard TopK selection that blocks gradients and fixes one activation ratio for every token, others apply a heavy sparsity regularization that costs performance. DECO instead lets sparsity arise from the architecture itself through differentiable ReLU-based routing, along with learnable expert-wise scaling that balances routed against shared experts. Its experts are non-gated MLPs, and their activation function, NormSiLU, keeps the routed-expert activation ratio low and stable, so only light regularization is needed. Experiments demonstrate that the established MoE baselines consistently leave a performance gap to an equally-budgeted dense model, and DECO removes it while activating only 20% of routed experts across six parameter scales from 0.11B to 7B. Our specialized acceleration kernel delivers a 2.93$\times$ speedup on Jetson AGX Orin compared with dense inference. Code and checkpoints are available at https://github.com/thunlp/DECO.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 11 |
| reproducibility | 8 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: sparsity
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Chenyang Song, Weilin Zhao, Xu Han, Chaojun Xiao, Yingfa Chen, Zhiyuan Liu
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/thunlp/DECO](https://github.com/thunlp/DECO)
- 阅读深度：metadata
