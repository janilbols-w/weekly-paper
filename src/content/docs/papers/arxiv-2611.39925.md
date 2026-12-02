---
title: "RAVEL-KV: Request-Level Analysis of Violation Events in KV-Cache Compression"
description: "Key--value (KV) cache compression reduces the memory cost of long-context large language model (LLM) inference, yet average task scores can obscure request-level failures."
---

**评分：44/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2611.39925) · [PDF](https://arxiv.org/pdf/2611.39925)

## 一句话摘要

Key--value (KV) cache compression reduces the memory cost of long-context large language model (LLM) inference, yet average task scores can obscure request-level failures.

## 为什么值得关注

待编辑增强。

## 摘要原文

Key--value (KV) cache compression reduces the memory cost of long-context large language model (LLM) inference, yet average task scores can obscure request-level failures. We present RAVEL-KV, a controlled request-level characterization of heterogeneous KV-cache compression. We evaluate 27,951 Mistral-7B-Instruct v0.2 generations over 1,331 LongBench requests, nine tasks, four compression mechanisms, and five retained-token budgets. At a FullKV-relative quality-loss tolerance of 0.10, 16.26% of compressed request--configuration pairs violate the threshold, with failures strongly dependent on mechanism and budget. A lightweight predictor identifies these violations before compressed execution, achieving 0.8719\pm0.0026 AUROC and 0.5941\pm0.0098 AUPRC across five repeated request-grouped evaluations. A request-wise oracle achieves 94.17% mean nominal retained-token saving with zero violations, revealing substantial adaptive-execution headroom. These results motivate treating KV-cache compression as a request-level risk problem rather than solely an average-quality problem.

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

- taxonomy keywords: kv-cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Saim Rehman, Muhammad Shafique
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
