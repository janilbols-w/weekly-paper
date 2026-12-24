---
title: "Revisiting Transformers through the Lens of Low Entropy and Dynamic Sparsity"
description: "Compression has emerged as an important perspective for understanding Transformers, encompassing both data compression and model compression."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2504.18929) · [PDF](https://arxiv.org/pdf/2504.18929)

## 一句话摘要

Compression has emerged as an important perspective for understanding Transformers, encompassing both data compression and model compression.

## 为什么值得关注

待编辑增强。

## 摘要原文

Compression has emerged as an important perspective for understanding Transformers, encompassing both data compression and model compression. However, evaluating either remains challenging in practice: the underlying target distribution is typically unknown, while the exponentially large input space hinders both entropy estimation and sparsity characterization. To address these challenges, we adopt a controlled experimental setting where the target distribution is predefined and the corresponding input space can be exhaustively explored. From the data compression perspective, we find that Transformers exhibit a low-entropy inductive bias: beyond fitting the target distribution, they tend to learn lower-entropy distributions, with this tendency becoming increasingly pronounced in larger models. Further analysis shows that the FFN module drives this bias. From the model compression perspective, we observe stronger dynamic sparsity in larger Transformers, which increasingly bypass attention computation and activate fewer FFN neurons. Interestingly, we find that neuron sparsity emerges in a jump-like manner during training and is closely associated with loss spikes. Together, our findings shed light on how Transformer compression manifests in both learned distributions and internal computation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: sparsity
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ruifeng Ren, Yong Liu
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
