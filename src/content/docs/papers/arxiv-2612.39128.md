---
title: "HBFound: Rebuilding the Foundations of HBF for Next-Generation AI Infrastructure"
description: "As large language models (LLMs) continue to scale, both memory capacity and bandwidth have become critical to efficient LLM serving."
---

**评分：42/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.39128) · [PDF](https://arxiv.org/pdf/2612.39128)

## 一句话摘要

As large language models (LLMs) continue to scale, both memory capacity and bandwidth have become critical to efficient LLM serving.

## 为什么值得关注

待编辑增强。

## 摘要原文

As large language models (LLMs) continue to scale, both memory capacity and bandwidth have become critical to efficient LLM serving. High Bandwidth Flash (HBF) bridges this gap by offering bandwidth approaching that of high-bandwidth memory with far higher capacity. However, existing HBF studies inherit the fixed page-read latency assumption of SSDs, which demands impractical plane parallelism while overlooking the state-dependent 3D NAND locality and shared-issue multi-plane dynamics exposed by the wide interface of HBF, thereby biasing both architectural conclusions and optimization directions for LLM serving. To address these challenges, we propose HBFound, a cross-layer framework that rebuilds the foundations of HBF from unique 3D NAND flash device characteristics up to the LLM serving system. HBFound captures geometry- and history-dependent 3D NAND read behaviors to build a silicon-grounded simulator (HSim), which models each read by the retained wordline and block state, while charging each parallel multi-plane read group by its slowest page. On top of HSim, HBFound co-designs an LLM-aware layout that keeps successive pages block-local within full read groups, together with device-aware locality scheduling (DALS) in the base die that charges each request flow by its marginal command latency and reorders reads only when doing so shortens the critical path. Evaluations on both model weights and KV caches from vLLM and SGLang demonstrate that access history alone shifts completion time by 5-8x under identical page balance, placement alone shifts bandwidth by up to 24x, and gated DALS in HBFound boosts HBF bandwidth by up to 2.72x over FIFO, establishing a rigorous foundation for HBF-based next-generation AI infrastructure.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Weikai Xu, Meng Li, Yuan Xie
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
