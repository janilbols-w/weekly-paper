---
title: "Spherical M\\\"obius-Poisson Density Networks: Native Probability-Density Representations, Hyperbolic Group Evolution, and Multi-Sphere Factorization"
description: "Standard autoregressive models like Transformers represent hidden states as unbounded Euclidean vectors without concentration semantics, estimating uncertainty via Softmax entropy or external probes."
---

**评分：39/100** · AI 基础设施 > 训练与数据中心基础设施 > 容错与弹性

[论文原文](https://arxiv.org/abs/2612.35132) · [PDF](https://arxiv.org/pdf/2612.35132)

## 一句话摘要

Standard autoregressive models like Transformers represent hidden states as unbounded Euclidean vectors without concentration semantics, estimating uncertainty via Softmax entropy or external probes.

## 为什么值得关注

待编辑增强。

## 摘要原文

Standard autoregressive models like Transformers represent hidden states as unbounded Euclidean vectors without concentration semantics, estimating uncertainty via Softmax entropy or external probes. Building on the M\"obius group reduction of spherical Kuramoto oscillators, we introduce MobiusPDN, an end-to-end sequence model in a multi-sphere density space without Euclidean residuals or linear heads. Tokens initialize as hyperbolic Poisson kernel densities and evolve inside $(\mathbb{B}^d)^M$, where $a_m\in\mathbb{B}^d$ encodes direction $a_m/\|a_m\|_2$ and concentration $r_m=\|a_m\|_2\in(0,1)$. Each layer forms driving fields from analytic barycenters and concentrations, applies an open-ball-preserving M\"obius step with shared $W\in\mathfrak{so}(d)$, and scores prototypes via hyperbolic Poisson log-kernels. Under strict parameter matching ($N_{\mathrm{MobiusPDN}}\le N_{\mathrm{TF}}$), RoPE Transformers stall at the prior plateau on two exact-Bayes tasks (KL 0.796, 1.827; norms 25-400), while multi-sphere MobiusPDN converges on all seeds (best KL 0.020, 0.026; $(S^{31})^4$: 0.026, 0.031). Fixed-radius ablations ($r\equiv 0.50$) solve changepoint tracking ($V=32$) but fail on conflict recall ($V=145$), while contrasting exact M\"obius evolution with a faster pullback approximation. Probe-free native radius detects conflict (AUROC 0.857 for $(S^{31})^4$, above entropy 0.761; 0.968 for $(S^{127})^1$, vs. 0.472 for Transformer norms). A 7-point sweep ($S^{127}$ to $S^1$) shows near-100% utilization, fault tolerance under masking, and cross-domain scaling laws. Base models ($W=0$) beat baselines on MAD fuzzy recall (NLL 0.132 vs. 0.416) and TinyStories 0.9M (PPL 18.73 vs. 19.23), while on WikiText-103 (3.36M, 15M tokens) MobiusPDN trails RoPE Transformer (80.90-82.28 vs. 68.57 PPL).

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

- taxonomy keywords: fault tolerance
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Huazhen Ding, Ben Niu
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
