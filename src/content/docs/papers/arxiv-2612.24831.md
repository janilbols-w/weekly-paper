---
title: "Forgetting Is Affordable When Information Is Recoverable: Unbounded-Context Hybrid LLMs with $O(1)$ GPU Memory"
description: "Conventional key-value (KV) caches grow linearly in GPU memory with context length $T$."
---

**评分：44/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.24831) · [PDF](https://arxiv.org/pdf/2612.24831)

## 一句话摘要

Conventional key-value (KV) caches grow linearly in GPU memory with context length $T$.

## 为什么值得关注

待编辑增强。

## 摘要原文

Conventional key-value (KV) caches grow linearly in GPU memory with context length $T$. We introduce SpillKV, a four-tier memory architecture for hybrid recurrent-attention LLMs built on one principle: forgetting is affordable when information is recoverable. SpillKV bounds GPU memory and per-step cache reads to $O(1)$ across recent tokens (L0), a fixed recurrent summary (L1), and learned verbatim passages (L2), while mirroring the full transcript as host text (L3). Through frozen-prefill reinforcement learning over internal cache-status cues, the model learns to tell what it remembers from what has faded or overflowed--answering directly when facts fit in GPU memory, or searching L3 and re-reading excerpts without prefix recomputation. On Qwen3.5-9B and Qwen3.6-35B-A3B, SpillKV yields three findings: (i) general skill is preserved (comparable five-benchmark averages); (ii) forgetting stays recoverable across millions of tokens--reaching 8/9 boundary-exact (5/9 strict) paired 4M recall on 9B in flat GPU memory vs. 1/9 for 16x YaRN, and adaptively shifting 9B 1M lookups from 0% to 100% across 1--10,000 facts; and (iii) selective memory strengthens long-horizon agents, more than doubling 35B-A3B LongMemEval over a matched sliding-window agent (20.5 to 45.3 at $KV \le 768$, ~130x smaller than 100K Full-GQA KV).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yingming Mao, Siyuan Feng
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
