---
title: "Same Text, Different Cache: Characterizing KV Cache Interventions in LLM Agents"
description: "The context of a large language model (LLM) agent grows with every tool response."
---

**评分：46/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.44916) · [PDF](https://arxiv.org/pdf/2612.44916)

## 一句话摘要

The context of a large language model (LLM) agent grows with every tool response.

## 为什么值得关注

待编辑增强。

## 摘要原文

The context of a large language model (LLM) agent grows with every tool response. A serving system can free memory by removing the responses the agent has acted on from the key-value (KV) cache. The cache entries of the agent's own messages stay, and they still depend on what was removed. We introduce a method that replays single LLM calls with different cache contents and measures how the agent's next action changes, and apply it to three open-weight LLMs on a coding and a search benchmark. Removing up to 81.4% of the context from the cache changes the agent's next action at least 83.7% less than removing all earlier messages and responses. When the cache is later evicted, recomputing it from only the remaining context gives the first token up to 12.7 times sooner than recomputing it from the full context. Compared with the full recomputation, the cheaper one changes the agent's next action at least 84.9% less than removing all earlier messages and responses. These results suggest that a serving system can remove these tool responses from the cache, keep the agent's messages, and recompute an evicted cache from the remaining context. We propose the method as a protocol that future work on cache management for LLM agents can use to free GPU memory safely.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 8 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Arya Raeesi, Isak Olav Sj{\o}berg, Einar N{\ae}vdal
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
