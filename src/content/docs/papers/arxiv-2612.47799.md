---
title: "What Must an Agent Know Before Switching Tools? Certified Recovery after Partial Batch Execution"
description: "When an agent's batch tool call times out after partial execution and the original endpoint becomes unavailable, the agent must replan across alternative tools whose deduplication scope, granularity, and side effects may differ."
---

**评分：39/100** · AI 基础设施 > 服务平台 > 可观测性与 Benchmark

[论文原文](https://arxiv.org/abs/2612.47799) · [PDF](https://arxiv.org/pdf/2612.47799)

## 一句话摘要

When an agent's batch tool call times out after partial execution and the original endpoint becomes unavailable, the agent must replan across alternative tools whose deduplication scope, granularity, and side effects may differ.

## 为什么值得关注

待编辑增强。

## 摘要原文

When an agent's batch tool call times out after partial execution and the original endpoint becomes unavailable, the agent must replan across alternative tools whose deduplication scope, granularity, and side effects may differ. We study the exact observation and contract requirements for safe cross-tool recovery so that every authorized effect occurs at most once on every prefix and exactly once at termination across all histories consistent with post-failure evidence. Relative to an adapter-supplied completion boundary and contract model, fallback actions map to disjoint unconditional-append ($U$) and cross-history idempotent-guard ($G$) sets over a belief set $B \subseteq 2^E$. While conditional recovery is an instance of strong planning under partial observability, we prove a necessary and sufficient per-effect projection criterion showing that fixed write-plan validity depends on $B$ solely through $(L(B), H(B)) = (\bigcap_{w\in B} w, \bigcup_{w\in B} w)$: safe recovery need not identify the exact failure history, and leaf write search collapses the ambient $2^{2^{|E|}}$-element belief lattice to at most $3^{|E|}$ pairs while eliminating $O(|B|)$ per-edge world simulation, though pairwise compatibility fails to imply group recoverability under mixed $(U, G)$ contracts. We pair our synthesizer (ATOS-K0) with a zero-shared-code verifier for policy trees and bounded refutation DAGs inside a contract-conditional SQLite WAL runtime. Across black-box probes, a native git update-ref benchmark, a 288-cell grid, 120 sealed task families, and 291 live LLM calls (gpt-5.3-codex, grok-4.7) over 24 cases, ATOS-K0 certifies 100% of solvable instances with 0% duplicates, beats a guard-aware early-stopping baseline by +8.3% (95% CI: [4.2%, 13.3%]), runs 11.4x faster at $n=8$, and shows $(U, G)$ normalization drives +14.6% (95% CI: [5.2%, 25.0%]) of LLM open-loop gain.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: observability
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jiapeng Li (Microsoft)
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
