---
title: "The Convexity Law of Prefix Caching: The Price of Prefix-Closure, Throughput-Tail-Latency Tradeoffs, and Competitive Eviction"
description: "In LLM prefix caching, recomputing a missing KV block at depth d incurs prefill cost c(d) = alpha + beta*d: cumulative prefix cost F(s) = alpha*s + (beta/2)*s^2 is strictly convex in s, making missing-suffix recomputation F(L) - F(s) strictly concave in s and evicted tail length x = L - s."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.43476) · [PDF](https://arxiv.org/pdf/2612.43476)

## 一句话摘要

In LLM prefix caching, recomputing a missing KV block at depth d incurs prefill cost c(d) = alpha + beta*d: cumulative prefix cost F(s) = alpha*s + (beta/2)*s^2 is strictly convex in s, making missing-suffix recomputation F(L) - F(s) strictly concave in s and evicted tail length x = L - s.

## 为什么值得关注

待编辑增强。

## 摘要原文

In LLM prefix caching, recomputing a missing KV block at depth d incurs prefill cost c(d) = alpha + beta*d: cumulative prefix cost F(s) = alpha*s + (beta/2)*s^2 is strictly convex in s, making missing-suffix recomputation F(L) - F(s) strictly concave in s and evicted tail length x = L - s. Governed by rho(L) = beta*L/(2*alpha), this duality raises a core question: even for an omniscient offline oracle, how much unavoidable recomputation does prefix-closure impose? First, we prove a tight Offline-Optimal Price of Prefix-Closure (Theorem 1): prefix-closure is free at beta = 0 (OPT_PC = OPT_GT), yet incurs a tight Theta(1 + rho(L)) worst-case penalty for beta > 0, lower-bounded by 1 + beta*(L-1)/(2*alpha) (within epsilon from empty cache) and upper-bounded by OPT_PC infinity), whereas gap-tolerant head eviction reverses both to (1/m)x compute and (1/m^2)x C_max as rho -> infinity. Third, we prove an explicit k/2 + (beta/(4*alpha))*k*(k-2) competitive lower bound for Radix-LRU, Radix-RR, and pinned Gap-SIEVE (k >= 6, Theorem 3), and prove exact-min Adaptive-Prefix-Landlord (APL) is (M_max/r_min)*k-competitive under pinning and batch eviction (Theorem 4). Exact MILP sweeps, 1.26B real KV accesses, 20-seed CRN queues, and RTX 5060 Qwen2.5-7B runs validate our bounds; both Gap-APL variants beat LRU in CSR across all six freeinference/chutes settings (full: +11.79 pp at 16k, -39.6% TurnP99 at 64k; no-ghost: +12.30 pp at 16k).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: prefix caching
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yuyang Zhang
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
