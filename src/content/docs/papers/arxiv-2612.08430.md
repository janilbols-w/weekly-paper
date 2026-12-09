---
title: "Trust-region Constraint Improves Continual Learning of Self-distillation Fine-tuning"
description: "Continually adapting large language models to new domains risks erasing capabilities acquired during pretraining."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.08430) · [PDF](https://arxiv.org/pdf/2612.08430)

## 一句话摘要

Continually adapting large language models to new domains risks erasing capabilities acquired during pretraining.

## 为什么值得关注

待编辑增强。

## 摘要原文

Continually adapting large language models to new domains risks erasing capabilities acquired during pretraining. Self-Distillation Fine-Tuning (SDFT) mitigates this problem by using a demonstration-conditioned version of the model as an on-policy teacher. We show, however, that although this teacher is substantially closer to the student than one-hot supervision on average, its teacher--policy divergence remains strongly heavy-tailed across model families and adaptation domains. A controlled down-weighting intervention further shows that high-divergence teachers contribute disproportionately to forgetting. Motivated by this finding, we introduce Trust-Region Constrained Self-Distillation Fine-Tuning (TRSD), which constructs a sample-wise trust-region-constrained teacher distribution that remains faithful to the demonstration-conditioned teacher while limiting its divergence from the current student. Formulated over the $f$-divergence family, TRSD induces distinct teacher-distribution geometries for forward KL, reverse KL, and squared Hellinger distance without requiring an additional model forward pass beyond SDFT. Across tool use, scientific question answering, and medical reasoning, TRSD improves instruction-following over SDFT, generally without requiring weaker task accuracy. These gains persist under sequential adaptation and broad hyperparameter sweeps. Our results establish teacher calibration as an important principle for continual self-distillation. Code is available at https://github.com/RicharMd/TRSD.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Yiteng Mao, Wendi Li, Sharon Li
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/RicharMd/TRSD](https://github.com/RicharMd/TRSD)
- 阅读深度：metadata
