---
title: "Contour Monte Carlo: Sampling via Energy Level Sets"
description: "Efficient sampling from complex probability distributions is a fundamental task in statistics and machine learning."
---

**评分：45/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.32441) · [PDF](https://arxiv.org/pdf/2612.32441)

## 一句话摘要

Efficient sampling from complex probability distributions is a fundamental task in statistics and machine learning.

## 为什么值得关注

待编辑增强。

## 摘要原文

Efficient sampling from complex probability distributions is a fundamental task in statistics and machine learning. Markov chain Monte Carlo (MCMC) remains one of the most widely used tools for this. However, even state-of-the-art samplers, such as the NUTS implementations in Stan and Turing.jl, can converge slowly on ill-conditioned, heavy-tailed, or near-degenerate targets. We identify that sampling error can be decomposed into two terms: mismatch in the potential energy (PE) marginal, and average conditional mismatch across PE level sets. We propose Contour Monte Carlo (CMC), which corrects each of these in turn: first by drawing energies $u_i$ from the PE marginal, and then by sampling states on the corresponding level sets. For a broad family of radial targets, including the Gaussian and Student's $t$ distributions, both stages admit closed-form draws, so CMC is exact and requires no Markov chain. Beyond this, for general targets, we estimate the PE marginal using umbrella sampling with MBAR, then run constrained MCMC on the sampled level sets, initialised from energy-matched umbrella samples (which tend to lie in regions of high conditional mass). These level-set chains are embarrassingly parallel, and therefore well-suited to modern accelerator hardware. Across a broad suite of benchmarks spanning synthetic targets and real-world inference problems (several of which are drawn from posteriordb), we demonstrate that CMC achieves substantially faster convergence than HMC and NUTS baselines on geometrically challenging targets. A reference implementation of CMC is available at https://github.com/VarunJain268/ContourMonteCarlo_release.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Varun Jain, Hong Ge
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/VarunJain268/ContourMonteCarlo_release](https://github.com/VarunJain268/ContourMonteCarlo_release)
- 阅读深度：metadata
