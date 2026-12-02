---
title: "TAMER: Taming Write Amplification and Wear to Extend High-Bandwidth Flash Lifetime for LLM Serving"
description: "High-bandwidth flash (HBF) offers read bandwidth comparable to that of high-bandwidth memory at a much higher capacity, enough to hold the weights and the key-value (KV) cache of large language models (LLMs)."
---

**评分：42/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2611.40457) · [PDF](https://arxiv.org/pdf/2611.40457)

## 一句话摘要

High-bandwidth flash (HBF) offers read bandwidth comparable to that of high-bandwidth memory at a much higher capacity, enough to hold the weights and the key-value (KV) cache of large language models (LLMs).

## 为什么值得关注

待编辑增强。

## 摘要原文

High-bandwidth flash (HBF) offers read bandwidth comparable to that of high-bandwidth memory at a much higher capacity, enough to hold the weights and the key-value (KV) cache of large language models (LLMs). However, flash wears out after a limited number of program/erase cycles, and HBF is integrated into the package and cannot be replaced, so wear leveling is essential for HBF-based LLM serving systems. Yet no existing HBF design provides it, and the device fails far earlier than its erase budget allows, because per-request KV eviction amplifies writes, block selection ignores erase counts, and the blocks that hold weights are never erased. To address these challenges, we propose TAMER, the first runtime-level wear-leveling framework for HBF without hardware flash translation layer, which requires no hardware modification, removes almost all write amplification with session packing and garbage collection, and evens out wear with wear-aware block selection. Moreover, TAMER introduces periodic weight-KV rotation to migrate static weights onto heavily worn blocks, allowing all blocks to evenly share the erase budget. Evaluations across four LLMs and four production traces show that TAMER reduces write amplification to at most 1.01 and extends HBF lifetime by 8.5$\times$ to 123.1$\times$ with negligible overhead, demonstrating the strong potential of durable HBF-based next-generation AI infrastructure.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yi Sun, Weikai Xu, Shuzhang Zhong, Xin Fan, Qi Liu, Tongbin Zhao, Meng Li, Yuan Xie
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
