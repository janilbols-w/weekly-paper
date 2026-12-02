---
title: "jVMC 2.0: A modular and scalable library for neural quantum states"
description: "We present jVMC 2.0, the second generation of the JAX-based jVMC library for variational Monte Carlo with neural quantum states."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2611.41541) · [PDF](https://arxiv.org/pdf/2611.41541)

## 一句话摘要

We present jVMC 2.0, the second generation of the JAX-based jVMC library for variational Monte Carlo with neural quantum states.

## 为什么值得关注

待编辑增强。

## 摘要原文

We present jVMC 2.0, the second generation of the JAX-based jVMC library for variational Monte Carlo with neural quantum states. This new version was rebuilt from the ground up for large-scale simulations: samples, network evaluations and Jacobian products are sharded across multiple GPUs and nodes, and memory-efficient distributed linear algebra allows models with large numbers of parameters. A modular design around networks, samplers, operators, objective functions, solvers, time integrators and optimizers makes the library easy to extend, and it now supports continuous-space systems, fermions, symmetry projections, autoregressive and transformer architectures, and mixed-precision arithmetic. After benchmarking its scaling across devices, we showcase exemplary applications: ground states of the frustrated $J_1$--$J_2$ model with mixed precision and of electrons in a two-dimensional quantum dot, and quench dynamics in the two-dimensional transverse-field Ising model on lattices of up to $10\times10$ sites.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: mixed precision
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Massimo Solinas, Sven Benjamin Ko\v{z}i\'c, Wladislaw Krinitsin, Jonas B. Rigo, Noe Salmeron, Markus Schmitt
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
