---
title: "Toward Reliable RAN and Unthrottled LLM Serving for AI-and-RAN"
description: "AI-and-RAN shares a GPU between radio access network (RAN) physical-layer (PHY) processing and large language model (LLM) serving in the mobile networks."
---

**评分：44/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.47705) · [PDF](https://arxiv.org/pdf/2612.47705)

## 一句话摘要

AI-and-RAN shares a GPU between radio access network (RAN) physical-layer (PHY) processing and large language model (LLM) serving in the mobile networks.

## 为什么值得关注

待编辑增强。

## 摘要原文

AI-and-RAN shares a GPU between radio access network (RAN) physical-layer (PHY) processing and large language model (LLM) serving in the mobile networks. To be practical, it must provide both 1) PHY reliability, meeting the 1 ms slot deadline in 99.999% of all slots, and 2) high LLM throughput. State-of-the-art (SOTA) frameworks pursue both goals by adjusting the streaming multiprocessor (SM) quotas for the PHY and LLM as PHY load varies. However, we show that they achieve neither: the PHY misses its deadline in 5.4-37.9% of slots, and the LLM reaches only 0-68% of its ideal throughput. We identify two root causes. First, quota switching overrun: quota switching takes milliseconds to seconds, which spans up to thousands of slots. Second, protective throttling: the frameworks cannot size the proper quotas for co-execution of PHY and LLM, so they leave either spare GPU capacity idle or pause the LLM to guarantee the PHY. We propose Glare, a new AI-and-RAN framework that solves both. Glare decouples GPU memory from pre-created SM contexts and reshapes LLM execution into sub-slot units so that every quota switching finishes before the next slot begins without any reload. Glare also builds on our finding that the right SM quota absorbs the slowdown that the LLM causes to the PHY and fits per-slot quotas, which removes both the idle SMs and the LLM pauses. With NVIDIA Aerial on real-world workloads, Glare achieves 99.999% PHY reliability, reducing the deadline violations by more than three orders of magnitude, and improves LLM throughput by up to 3.85$\times$ over SOTAs.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Hwiju Cho, Younghun Go, Joonhyuk Kang, Chuck Yoo, Gyeongsik Yang
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
