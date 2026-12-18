---
title: "From Code to Weights: LLM-Assisted Synthesis of Programmable Neural Circuits for Cloud Resource Management"
description: "Recent advances in large language models (LLMs) and LLM agents raise the possibility of representing conventional algorithms as neural computations without training."
---

**评分：40/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.25465) · [PDF](https://arxiv.org/pdf/2612.25465)

## 一句话摘要

Recent advances in large language models (LLMs) and LLM agents raise the possibility of representing conventional algorithms as neural computations without training.

## 为什么值得关注

待编辑增强。

## 摘要原文

Recent advances in large language models (LLMs) and LLM agents raise the possibility of representing conventional algorithms as neural computations without training. In this paper, we investigate whether LLM agents can design neural architectures and program their numerical coefficients to reproduce deterministic cloud resource-management algorithms. Using three workload-placement algorithms of increasing complexity, we evaluate five LLM-assisted construction methods across two paradigms: Explicit Algorithmic Construction, which jointly constructs architectures and coefficients, and Weight-Space Synthesis, which separates architectural design from feedback-guided coefficient construction. Across 75 independent trials, Weight-Space Synthesis achieves higher success (45/45 versus 26/30) with lower agent execution time and output-token consumption. Another 45 numerical synthesis trials validate coefficient construction, while modifying only six coefficients adapts an existing circuit to additional placement constraints without architectural changes. The circuits reproduce reference algorithm execution across 900 scenarios and 88,500 state-transition checks. Profiling-guided architectural optimizations achieve median GPU-resident speedups of $1.71\times$ and $1.54\times$ for conflict- and capacity-constrained placement, respectively, and a $56.60\times$ median reduction in peak incremental GPU memory under structured interference, compared with the original circuits. Although optimized conventional implementations remain competitive, neural circuits achieve end-to-end performance advantages in selected configurations. These findings demonstrate the potential of LLMs to encode, adapt, and optimize deterministic algorithms through fixed-weight neural architectures, opening opportunities to integrate conventional algorithms with learned capabilities within shared computational architectures.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Moysis Symeonides
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
