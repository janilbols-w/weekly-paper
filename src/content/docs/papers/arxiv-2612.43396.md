---
title: "Plait: Keeping LLM Inference Alive Across Accelerator Vendors and Pipeline Layouts"
description: "Can a language model keep generating for the same request when a worker fails and the spare accelerator comes from a different vendor?"
---

**评分：41/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.43396) · [PDF](https://arxiv.org/pdf/2612.43396)

## 一句话摘要

Can a language model keep generating for the same request when a worker fails and the spare accelerator comes from a different vendor?

## 为什么值得关注

待编辑增强。

## 摘要原文

Can a language model keep generating for the same request when a worker fails and the spare accelerator comes from a different vendor? Plait pairs a remote checkpoint of the input stage with a local undo image on the sampling stage. Both refer to the last token published to the scheduler. A replacement can restore attention and recurrent state by layer, even if the pipeline boundary moves. We killed the NVIDIA RTX 3090 worker after token 12 in a two-host BF16 Qwen3.5-35B-A3B pipeline. A T-Head Zhenwu 810E took over its eight layers. In a separate run it also took four layers from the surviving accelerator, changing the split from 8/32 to 12/28. The original request resumed with a single-token step in both layouts. At the original split, all three protected runs matched all 28 token IDs from uninterrupted generation. Warm prefix replay and restart both finished but first differed at token 16 in all six controls. Median time from the kill signal to the next token was 4.71 s with state transfer, 4.74 s with replay and 33.26 s with restart. Before the fault, the median of the per-run mean token gaps rose from 96 ms with replay to 396 ms with synchronous protection. The result demonstrates continuity on one greedy workload at a substantial cost during normal decoding.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Huanbing Lu (Alibaba Group)
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
