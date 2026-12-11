---
title: "Tandem: Keeping Every Agent Program Fast with Program-Aware KV Reuse"
description: "Agents built on large language models (LLMs) complete tasks through sequences of LLM requests interleaved with tool calls, which we call programs."
---

**评分：38/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.14344) · [PDF](https://arxiv.org/pdf/2612.14344)

## 一句话摘要

Agents built on large language models (LLMs) complete tasks through sequences of LLM requests interleaved with tool calls, which we call programs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Agents built on large language models (LLMs) complete tasks through sequences of LLM requests interleaved with tool calls, which we call programs. Since users wait for entire programs, service providers seek to keep program completion times low while offering differentiated service through service classes, such as Premium and Standard, with different latency objectives. However, at high concurrency, growing program contexts compete for GPU memory, and independent routing, scheduling, and caching decisions can repeatedly delay some programs, even when overall key-value (KV) cache reuse is high. We present Tandem, an agent-serving system that coordinates these decisions to reduce maximum program completion time while supporting differentiated service. Its router and instance schedulers share an ordering rule based on uncached prompt length divided by service-class weight. This rule lets the router anticipate scheduling decisions when placing programs while giving Premium requests precedence without strict priority. To limit memory contention and preserve reusable KV across instances, Tandem controls program admission and uses program state to manage a shared write-back CPU KV pool. Across two coding-agent traces and two LLMs, at high load, Tandem reduces maximum program completion time and the age of the oldest unfinished program by factors of 1.8-4.9 and 1.7-7.7, respectively, while completing 3-65% more programs than the best baseline for each metric.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Karthik Namboori, Agrim Bari, Dhruv Deshmukh, Anjaly Parayil, Ankur Mallick, Sam Jacobs, Spyros Mastorakis, Renee St. Amant, Victor Rühle, Saravan Rajmohan
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
