---
title: "Efficient Assertion Judgment Needs More than a Good Detector: A Measurement Audit of Budget-Constrained Agentic Verification"
description: "Verifying LLM-agent claims against fixed evidence typically pairs a sentence selector with a stronger verifier."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.37895) · [PDF](https://arxiv.org/pdf/2612.37895)

## 一句话摘要

Verifying LLM-agent claims against fixed evidence typically pairs a sentence selector with a stronger verifier.

## 为什么值得关注

待编辑增强。

## 摘要原文

Verifying LLM-agent claims against fixed evidence typically pairs a sentence selector with a stronger verifier. We ask when a higher selection score actually lowers total verification loss. Across four complementary audits, we show that the answer depends on target labels, selection budgets, execution interface, and prefix caching. Switching the target label reverses selector rankings on identical scores. On the 4,745-sentence prose subset of 426 coding-agent reports, global selection favors mmBERT by 16 known errors; our allocation, ranking, and coverage (ARC) decomposition attributes 32.72 true positives to annotation coverage, offset by 16.72 from lower conditional precision. Under per-report budgets ($k=3$), none of 15 evidence-free selectors beats a length baseline, while only evidence-aware MiniCheck consistently does so on 343 fully annotated sources. On 343 sources, MiniCheck selected 19 more errors than length under the same top-three budget, but the verifier detected only eight more; at the default penalties, verifying all sentences in a batch yielded lower loss than either shortlist. Uncached single-sentence verification catches more errors than batching at 5.2 times the compute, while cached routing depends on realized prefix reuse. Local probes show strong reuse for pure-attention models, but hybrid Qwen3.5-4B recomputes 516--517 tokens on 71/72 follow-up calls on llama.cpp. We provide a cache-aware cost model and a five-item audit checklist.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: prefix caching
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Mujing Li
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
