---
title: "SymbioSys: Co-Adapting Agentic Workflows and LLM Serving Capacity"
description: "Large language models (LLMs) with multi-step agentic workflows can solve increasingly complex applications, but often incur high inference costs and long job completion times (JCT)."
---

**评分：44/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.32668) · [PDF](https://arxiv.org/pdf/2612.32668)

## 一句话摘要

Large language models (LLMs) with multi-step agentic workflows can solve increasingly complex applications, but often incur high inference costs and long job completion times (JCT).

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) with multi-step agentic workflows can solve increasingly complex applications, but often incur high inference costs and long job completion times (JCT). Neither more nor less computation is always better: the appropriate workflow and model selection depend on task complexity, model capabilities, costs, and latencies that vary with load. Existing approaches typically optimize workflows for task quality and LLM serving for latency or cost separately. Recent efforts have begun to bridge this gap but rely on pre-collected quality and performance profiles, which cannot capture every task and changing serving states. We present \textsc{SymbioSys}, a reasoning-guided LLM serving system that leverages LLMs' task understanding and reusable execution experience to jointly adapt workflows and model selection to task requirements and available resources. By learning this experience offline, \textsc{SymbioSys} enables lightweight online adaptation without repeated online search or model fine-tuning. In GPU-based serving experiments, \textsc{SymbioSys} matches or exceeds the best baseline's quality at every load level with up to 2.5$\times$ lower mean JCT than the fastest baseline, with gains across hardware settings and LLM families. On commercial APIs, it approaches the best-performing Claude model's quality at up to 2.1$\times$ lower inference cost.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yufan Du, Yuhang Du, Chengxuan Wang, Zishen Wan, Shan Yu, Xuanfei Ren, Zifan He, Zijian Ding, Blaise Tine, Jason Cong
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
