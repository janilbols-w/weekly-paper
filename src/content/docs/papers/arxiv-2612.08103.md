---
title: "Mol-1: Open Frontier Biomolecular Intelligence"
description: "We introduce Mol-1, a biomolecular foundation model for predicting molecular complexes and incorporating biological knowledge into those predictions."
---

**评分：39/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.08103) · [PDF](https://arxiv.org/pdf/2612.08103)

## 一句话摘要

We introduce Mol-1, a biomolecular foundation model for predicting molecular complexes and incorporating biological knowledge into those predictions.

## 为什么值得关注

待编辑增强。

## 摘要原文

We introduce Mol-1, a biomolecular foundation model for predicting molecular complexes and incorporating biological knowledge into those predictions. Mol-1 achieves frontier performance on structure prediction tasks spanning key modalities in drug discovery, including antibodies, small molecules, peptides, and molecular glues. We put these predictive capabilities of Mol-1 to work in large molecular assembly and antibody design. Coupled with a task-specific workflow operated by a long-running agent, Mol-1 predicts assemblies of up to 60,000 tokens on a single NVIDIA H20 GPU, outperforming Anthropic's reported results on nine of ten evaluated assemblies. Using an earlier checkpoint of Mol-1, we developed a de novo VHH design workflow that yielded binding hits across 17 targets, including GPCRs, costimulatory receptors, and cytokines. Beyond binding, selected designs showed receptor-modulating activity and favorable biophysical properties. BCMA designs achieved SPR affinities as low as 43 pM, while experimental feedback increased the functional hit rate of 4-1BB designs from 7\% to 85\% in a second round. These studies show how molecular predictions can support both complex structural modeling and experimentally tested design. We release base Mol-1 on GitHub (GitHub - molence/Mol-1: Open Frontier Biomolecular Intelligence) and host it on our web server (https://lab.molence.com), enabling researchers to evaluate the models independently, build on their capabilities, and pursue new biological questions.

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

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Molence Research Team
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
