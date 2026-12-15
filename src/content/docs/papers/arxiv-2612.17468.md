---
title: "Millrace: Efficient Pipelined Training for Speculative Decoding"
description: "Speculative decoding accelerates large language model inference by using a smaller draft model to propose tokens for the larger model to verify in parallel."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.17468) · [PDF](https://arxiv.org/pdf/2612.17468)

## 一句话摘要

Speculative decoding accelerates large language model inference by using a smaller draft model to propose tokens for the larger model to verify in parallel.

## 为什么值得关注

待编辑增强。

## 摘要原文

Speculative decoding accelerates large language model inference by using a smaller draft model to propose tokens for the larger model to verify in parallel. Modern drafts learn from the larger model's intermediate features, making their training cost depend on how these features are prepared and delivered. Storing all features for 250B tokens requires 7.68 PB with a 92B model, yet preparing them during training can leave trainers waiting for complete inputs. We present Millrace, a streaming system based on the observation that record selections and reuse can be known before expensive feature computation. Replaying the configured sampler ahead of execution exposes immediate demand and retention value while preserving its selections. This lets the system prepare features for upcoming inputs and retain frequently reused features in fast memory, reducing repeated reads and recomputation. An independent pool of high-bandwidth memory (HBM) Relay workers decouples shared features from producer buffers and delivers the required feature ranges into training inputs. Using this demand, Millrace chooses retention versus reconstruction, schedules contending operations jointly, and compares device partitions as training stages change. For Qwen3-8B, Millrace reduces the time spent on feature preparation and draft training by 40.5-57.6% across 8K-32K compared with the fastest baseline. A 4,432-step production run with a 92B feature producer demonstrates sustained draft training.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: draft model, speculative decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Si Shen, Chen Chen, Hao-Yuan He, Jiajie Huang, Pengfei Liu, Tingxuan Han, Jiaqi Zheng, Runzhou Liu, Xinqi Li, Zhongzhe Hu, Zhenhua Dong, Guihai Chen
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
