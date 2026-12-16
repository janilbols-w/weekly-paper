---
title: "KVStripe: Load-Balanced Execution of Decode Attention in LLM Serving"
description: "Each decode step advances every active request by one token, yet its attention tasks read histories that differ by more than an order of magnitude."
---

**评分：38/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.20395) · [PDF](https://arxiv.org/pdf/2612.20395)

## 一句话摘要

Each decode step advances every active request by one token, yet its attention tasks read histories that differ by more than an order of magnitude.

## 为什么值得关注

待编辑增强。

## 摘要原文

Each decode step advances every active request by one token, yet its attention tasks read histories that differ by more than an order of magnitude. Splitting a long history into ranges balances the work, but it also forces the serving worker to materialize partial results, reduce them, and deliver the output in the layout the engine expects. These realization costs grow with the number of pieces, so a split that shortens the largest task can still slow the service. We present KVStripe, a worker-level execution interface that publishes one per-step range map through the engine's graph runtime and resolves it against the engine's KV address map at every layer. We show that, at fixed merge parallelism, a common page limit is optimal for any proxy cost nondecreasing in the largest piece, the task count, and the merge fan-in, which reduces planning to a binary search and keeps the plan independent of the backend. Holding the plan fixed isolates the execution choices that matter: on C550, writing directly into the caller's output layout raises 40 ms goodput by 10.08% and 10.19%, comparable to the allocation rule's own gain, and reusing the physical page index adds 3.88% and 3.37%. Across SGLang/FlashInfer on H20, vLLM-Ascend on 910C, and vLLM on C550, matched replays raise goodput by 2.97-4.24%, 3.92-4.19%, and 11.94-12.11% at 1 s and 40 ms targets. On a separate C550 window, the arrival-rate bracket for 90% attainment moves from [0.325, 0.35)x to [0.475, 0.50)x and its TPOT deadline falls from about 42 to 20 ms. A fixed four-group worker captures the gain of online selection, and instrumented replays show that earlier completions change later forward sizes and counts.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Hailiang Zhao, Xianliang Chen, Zenong Ye, Qianchen Ding, Peng Chen, Xinkui Zhao, Wenguan Wang, Jianwei Yin, Shuiguang Deng
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
