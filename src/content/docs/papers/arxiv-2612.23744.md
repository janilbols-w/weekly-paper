---
title: "Payoff-Lifted Physics-Informed Deep Operator Networks for Option Pricing under Jump-Diffusion and Stochastic-Volatility Models"
description: "Can a unified physics-informed learning framework resolve payoff irregularities, capture nonlocal jump dynamics, and accurately price options across diverse market conditions?"
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.23744) · [PDF](https://arxiv.org/pdf/2612.23744)

## 一句话摘要

Can a unified physics-informed learning framework resolve payoff irregularities, capture nonlocal jump dynamics, and accurately price options across diverse market conditions?

## 为什么值得关注

待编辑增强。

## 摘要原文

Can a unified physics-informed learning framework resolve payoff irregularities, capture nonlocal jump dynamics, and accurately price options across diverse market conditions? We propose a payoff-lifted physics-informed DeepONet (PI-DeepONet) that embeds analytical payoff structure into a parameter-conditioned solution operator. Rather than learning the entire pricing solution, it learns only the remaining correction from governing equations, without labelled solution data. The framework combines GELU activations, time-sliced trapezoidal quadrature, mixed-precision Adam, and on-device float64 L-BFGS optimization. Across six non-smooth benchmarks involving Merton, Kou, local-volatility, and nonlinear-volatility models, it achieves maximum errors of $1.8\times10^{-9}$--$1.2\times10^{-8}$, compared with $1.7\times10^{-7}$ for a smooth benchmark. Greek mean squared errors remain below $10^{-12}$ on the non-smooth benchmarks and below $10^{-9}$ overall. Against a reproduced physics-informed neural network (PINN)~\cite{bansal2026application} on identical GPU hardware, PI-DeepONet achieves up to $2.1\times$ speedup with less than half the GPU memory consumption. For homogeneous pricing equations, a Black--Scholes lift reduces errors by factors of $8$--$31$, while parameter-conditioned operators enable millisecond-scale inference for unseen market regimes. Extending the framework to American puts under the Heston model using a European price lift and complementarity-based loss reduces pricing errors approximately sevenfold relative to a recent coupled-PINN approach. These results establish payoff-aware physics-informed operator learning as a promising framework for accurate, efficient, and reusable option pricing. Code and data: \pideeprepo{}.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Alok Kumar, Biswanath Barman, Rajendra K. Ray
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
