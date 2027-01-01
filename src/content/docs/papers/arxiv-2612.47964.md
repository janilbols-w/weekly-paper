---
title: "GenNova: Compute--State Disaggregation for Efficient LLM Serving"
description: "Multi-turn language model serving must make session history available as users or tools return while keeping device memory free for active batches."
---

**评分：48/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.47964) · [PDF](https://arxiv.org/pdf/2612.47964)

## 一句话摘要

Multi-turn language model serving must make session history available as users or tools return while keeping device memory free for active batches.

## 为什么值得关注

待编辑增强。

## 摘要原文

Multi-turn language model serving must make session history available as users or tools return while keeping device memory free for active batches. We introduce compute--state (CS) disaggregation, which schedules computation and state maintenance independently. Each batch waits for its own state, and each copy remains allocated until its accesses finish. GenNova implements this design on Ascend using captured graphs and native transfers with shared state addressing. In paired tests on the same runtime, enabling CS increased throughput by geometric-mean factors of 1.33 at 64 sessions and 1.18 at 96, with longer first-token waits at 64. In 27 externally clocked runs, GenNova, vLLM and SGLang met the joint completion and latency target in nine, nine and six runs, respectively. GenNova led both baselines in throughput at all six concurrency settings on three of four models. The repaired Qwen runtime answered 9,576 of 12,032 MMLU-Pro questions correctly.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving, model serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jingyuan Tian, Shuhao Zhang, Xiaofei Liao
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
