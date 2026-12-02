---
title: "ReSQue: Representative Surrogate Query for Streaming Video KV Cache Compression"
description: "Streaming video understanding requires multimodal large language models (MLLMs) to compress growing KV caches before future questions are known, risking the loss of relevant information."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2611.41446) · [PDF](https://arxiv.org/pdf/2611.41446)

## 一句话摘要

Streaming video understanding requires multimodal large language models (MLLMs) to compress growing KV caches before future questions are known, risking the loss of relevant information.

## 为什么值得关注

待编辑增强。

## 摘要原文

Streaming video understanding requires multimodal large language models (MLLMs) to compress growing KV caches before future questions are known, risking the loss of relevant information. We introduce ReSQue (Representative Surrogate Query), which directly learns reusable queries to preserve information needed by future questions. We define oracle attention as the attention averaged over possible future questions, whose highest-scoring tokens maximize expected attention retention for a fixed cache. Since this oracle is unavailable, ReSQue constructs target attention by averaging question attention for each calibration video and directly optimizes head-level query vectors to match its distribution. Once learned, these queries are reused across videos and compression rounds, scoring cached keys without additional model or scorer-network forward passes. We evaluate ReSQue on three MLLM backbones and four video QA benchmarks. ReSQue achieves the best or tied-best accuracy in 25 of 27 long-video settings. Further analyses demonstrate closer alignment with future-question attention and efficient streaming compression with low recurring computational overhead.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Daehyeon Choi, Sangwoo Youn, Chanho Park, Jaihoon Kim, Phillip Y. Lee, Byung-Kwan Lee, Minhyuk Sung
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
