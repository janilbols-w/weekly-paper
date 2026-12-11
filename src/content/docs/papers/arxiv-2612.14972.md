---
title: "CoPE: Correcting Propagated and Coupled Compression Errors for Post-Training LLM Pruning"
description: "Post-training pruning reduces the inference cost of large language models without retraining."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.14972) · [PDF](https://arxiv.org/pdf/2612.14972)

## 一句话摘要

Post-training pruning reduces the inference cost of large language models without retraining.

## 为什么值得关注

待编辑增强。

## 摘要原文

Post-training pruning reduces the inference cost of large language models without retraining. Most existing methods prune each linear layer in isolation,overlooking errors propagated from previously pruned layers and errors introduced when projections involved in the same attention operation are pruned independently.We present CoPE, which formulates post-training pruning as a sequence of dependent sparse projections. Each projection is defined by a corrected target and two curvature matrices constructed from the model pruned so far, allowing propagated and coupled errors to be expressed within the same sparse reconstruction objective. For propagated errors, CoPE estimates the inherited output residual from paired dense and progressively pruned streams and uses it to shift the projection target before mask selection. For coupled errors, CoPE first prunes one projection. It then uses the pruned projection to set the target and curvature for pruning its partner against the dense output of the complete attention operation.Across OPT and LLaMA models, integrating CoPE into Wanda, SparseGPT, and OBR improves performance under both unstructured and semi-structured sparsity, reducing perplexity by up to 46% while retaining practical post-training efficiency. These results extend layer-wise pruning beyond isolated weight reconstruction by correcting errors across sequential pruning steps and interdependent attention operations.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning, sparsity
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Heming Lu, Chao Zhang, Hang Zou, Li Wang, Samson Lasaulce, Lingyan Zhang, Kehua Guo, Merouane Abdelkader Debbah
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
