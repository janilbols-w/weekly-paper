---
title: "Stacking LLM Inference Optimizations: When Individual Speedups Fail to Combine"
description: "Inference deployments combine training-free techniques that are usually evaluated one at a time; we ask whether a technique's speedup on its own predicts whether to enable it alongside the others."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.29477) · [PDF](https://arxiv.org/pdf/2612.29477)

## 一句话摘要

Inference deployments combine training-free techniques that are usually evaluated one at a time; we ask whether a technique's speedup on its own predicts whether to enable it alongside the others.

## 为什么值得关注

待编辑增强。

## 摘要原文

Inference deployments combine training-free techniques that are usually evaluated one at a time; we ask whether a technique's speedup on its own predicts whether to enable it alongside the others. We measure all 32 combinations of prompt-lookup speculation, SnapKV eviction, windowed attention, int4 weights and a batch size of one or eight across three Qwen2.5 model sizes in ten implementation and workload contexts, and replay selection rules against the measured grid. Enabling every technique that helps alone can yield a poor choice: on the 7B model in our CUDA-graph loop, the best combination decodes 2.04 times as fast, a gap reproduced on a second GPU and partly caused by verifying nine positions per sequence, which increases the row count per weight-matrix multiplication and erases int4's gain under batching (verifying three positions narrows the gap to a factor of 1.20). In vLLM, the conditional slowdown appears in 11 of 13 Qwen settings with calibrated weights; with batch size fixed, the faster-alone rule in our measured grid is near-best about as often as random search with the same number of measurements. Backward elimination from the full stack finds the fastest combination in every context using 10 to 15 of the 32 measurements, yet at a quality tolerance of 0.02, only 12 of 18 quality-filtered choices meet the constraint on held-out items. Measure combinations using the intended runtime, batch size and evaluation metric, and check quality as well as speed.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int4
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Arif Billah, Jarin Anan Jasia
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
