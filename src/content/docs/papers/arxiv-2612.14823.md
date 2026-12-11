---
title: "Pylon: Exploiting Video Codec Structure for Efficient Agentic Video Analytics"
description: "Agentic video analytics systems answer queries over long videos via iterative evidence retrieval and vision-language model (VLM) inference."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.14823) · [PDF](https://arxiv.org/pdf/2612.14823)

## 一句话摘要

Agentic video analytics systems answer queries over long videos via iterative evidence retrieval and vision-language model (VLM) inference.

## 为什么值得关注

待编辑增强。

## 摘要原文

Agentic video analytics systems answer queries over long videos via iterative evidence retrieval and vision-language model (VLM) inference. Serving concurrent queries over shared video corpora incurs substantial compute and GPU memory costs for visual encoding and LLM prefilling. Yet our characterization reveals that much of this work is redundant: even distinct queries frequently converge on overlapping video intervals across timescales from seconds to minutes. However, existing evidence organization can yield different visual inputs even for overlapping events, limiting computation sharing, while caching intermediate states competes with active queries for GPU memory. Our key insight is that video codecs already expose frame organization and prediction dependencies to guide execution: keyframes (anchors) delimit query-independent frame ranges, while motion vectors and residuals (deltas) encode how dependent frames derive from their references. We present Pylon, an agentic video analytics system that extends the codec anchor-delta abstraction for visual computation sharing and on-demand state recovery. Pylon builds semantic events over keyframe-aligned execution units, preserving activity-level context while aligning semantic retrieval with physical execution. Through this mapping, Pylon identifies shared units across concurrent queries and encodes them once while keeping independent LLM contexts. Under limited GPU memory, Pylon retains keyframe states as reusable anchors and uses codec deltas to recover dependent-frame visual and key-value states on demand via motion transport and learned correction. Across two VLM families and three long-video benchmarks, Pylon achieves 29% higher goodput, a 1.9x end-to-end query speedup, and a 1-percentage-point accuracy gain on average over the best baseline for each metric.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Wenyan Chen, Yulin Zou, Francisco Romero, Dmitrii Ustiugov
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
