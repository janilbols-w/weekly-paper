---
title: "Partial Gating Improves Language Modeling in MoE Transformers"
description: "Multiplicative gating improves Transformer feed-forward networks (FFNs), but its additional projection reduces intermediate representation width under a fixed parameter budget."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > MoE 路由与专家优化

[论文原文](https://arxiv.org/abs/2611.20663) · [PDF](https://arxiv.org/pdf/2611.20663)

## 一句话摘要

Multiplicative gating improves Transformer feed-forward networks (FFNs), but its additional projection reduces intermediate representation width under a fixed parameter budget.

## 为什么值得关注

待编辑增强。

## 摘要原文

Multiplicative gating improves Transformer feed-forward networks (FFNs), but its additional projection reduces intermediate representation width under a fixed parameter budget. This trade-off is particularly important in Mixture-of-Experts (MoE) Transformers, where model capacity is distributed across individual experts. We introduce Partial Gated Linear Units (ParGLU), a simple expert architecture that combines parallel SwiGLU and squared-ReLU branches without increasing parameters or modifying expert routing. We conduct 100 pretraining runs on two corpora, spanning 30M to 1.03B parameters and approximately 247 billion training tokens. ParGLU outperforms SwiGLU across all three seeds at 75M and 152M and all 11 configurations in the scaling experiments. Controlled ablations reveal the importance of gating ratio, activation choice, expert width, and expert type. ParGLU achieves training throughput comparable to SwiGLU, even surpassing it in several configurations. Full fine-tuning further yields lower perplexity on all three downstream test sets. Token-level analyses reveal pronounced improvements on low-frequency tokens and high-entropy predictions. At 1.03B, ParGLU naturally produces 85.75% exact zero activations in its squared-ReLU branch, enabling a theoretical reduction of 21.44% in expert projection MACs. At nearly identical theoretical computation costs, ParGLU achieves 2.30% lower perplexity than magnitude-pruned SwiGLU. These results establish partial gating as a simple and effective design choice for MoE Transformers.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: expert routing
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yuting Ge
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
