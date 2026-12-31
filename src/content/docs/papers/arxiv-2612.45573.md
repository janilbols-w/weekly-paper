---
title: "BRACE-KV: Risk-Controlled Budget Selection for KV-Cache Compression"
description: "KV-cache memory is a major bottleneck for long-context LLM inference."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.45573) · [PDF](https://arxiv.org/pdf/2612.45573)

## 一句话摘要

KV-cache memory is a major bottleneck for long-context LLM inference.

## 为什么值得关注

待编辑增强。

## 摘要原文

KV-cache memory is a major bottleneck for long-context LLM inference. Most existing KV-cache compression methods assign a fixed cache budget to all requests, resulting in either overallocation, which wastes KV cache, or underallocation, which can cause degradation in the task performance score, a.k.a. the task score. We present BRACE-KV, a framework that selects a cache budget for each request while controlling the probability of KV-cache underallocation. Because the task score does not always increase with a higher cache budget, BRACE-KV defines the stable budget requirement as the smallest cache budget from which all higher tested budgets remain within a predefined performance tolerance of the FullKV score (the task score obtained using the complete KV cache without compression). We prove that KV-cache underallocation is characterized by a single critical score per request, enabling calibration of the decision threshold on held-out data with a high-probability guarantee over the calibration sample that the future underallocation risk does not exceed a user-specified target. Across four 8B model-backend settings on LongBench, BRACE-KV with critical-score calibration uses the lowest mean selected budget of any calibrated policy, 38.86% of FullKV under the prescribed underallocation risk limit. A calibrated fixed policy subject to the same limit uses 2.32x as much budget. A dataset-identity routing diagnostic further indicates that the critical-score policy recovers 91.8% of the fixed-to-routing budget gap without using dataset identity at inference.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache, kv-cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Hyunjin Yi, Oteo Mamo, Olga Kogiou, Guang Wang, Weikuan Yu
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
