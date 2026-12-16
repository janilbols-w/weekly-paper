---
title: "Mooring: Scaling AI Agent Sandboxing with Memory Tiering and Pooling over CXL"
description: "AI agents execute commands in sandboxes, typically microVMs, which wait for the LLM or a user for most of their lifetime while holding all of their memory."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.21578) · [PDF](https://arxiv.org/pdf/2612.21578)

## 一句话摘要

AI agents execute commands in sandboxes, typically microVMs, which wait for the LLM or a user for most of their lifetime while holding all of their memory.

## 为什么值得关注

待编辑增强。

## 摘要原文

AI agents execute commands in sandboxes, typically microVMs, which wait for the LLM or a user for most of their lifetime while holding all of their memory. Memory therefore limits how many sandboxes a node can host, and short bursts of commands still exceed its cores. Snapshots and compression reclaim this memory, but the restore before the next command often takes longer than the command itself. Adding CXL memory to each node avoids the restore, but the idle pages of waiting sandboxes remain in DRAM, and one node can exhaust its memory or cores while another has spare capacity. We present Mooring, which builds on the insight that, while a sandbox waits, its memory need not stay in DRAM and its next command need not run on the same node. Within a node, memory tiering moves the pages of the longest-waiting sandboxes to CXL memory under memory pressure, where the next command accesses them without a restore. Across nodes, memory pooling shares the CXL memory, which absorbs imbalance in memory demand and enables lightweight migration: a waiting sandbox resumes on a node with idle cores and accesses its pooled memory in place. In our evaluation on a two-node testbed with a shared CXL memory device, Mooring hosted 3.6x as many sandboxes as a baseline that reserves their memory in DRAM. Commands took 1.27x their DRAM-only time, compared with 4.05x with snapshots, and pooling and migration reduced this slowdown from 1.44x to 1.28x under imbalanced load.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: memory tiering
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Igjae Kim, Kwanghoon Choi, Hongjin Kim, Minho Ha, Jeongseob Ahn, Jaehyuk Huh
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
