---
title: "LOON: Efficient Self-Speculative Decoding for Looped Language Models on Mobile NPUs"
description: "Looped language models reuse weights across rounds, allowing deeper computation to improve reasoning within a fixed weight memory budget."
---

**评分：52/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](http://arxiv.org/abs/2612.05572v1) · [PDF](https://arxiv.org/pdf/2612.05572v1)

## 一句话摘要

Looped language models reuse weights across rounds, allowing deeper computation to improve reasoning within a fixed weight memory budget.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped language models reuse weights across rounds, allowing deeper computation to improve reasoning within a fixed weight memory budget. This makes them attractive for smartphones. Sharing weights saves parameters, but generating each token still requires multiple sequential rounds of computation, slowing autoregressive decoding. We use self-speculative decoding on mobile NPUs to accelerate generation. Cross-round methods let a draft token start its first round while an earlier token advances through later rounds. This exposes parallelism within a decoding step, but existing methods struggle to exploit it fully on mobile NPUs. Tokens ready in the same step can share projection weights across rounds, but small batches can finish computing before the next weight block is ready. Even at the same batch size, attention becomes more expensive when tokens span more rounds and must read more distinct histories. At the output head, spare matrix rows offer a way to check drafts early and avoid further work on an incorrect continuation. We present LOON, a training-free inference system that accelerates self-speculative decoding for looped language models on mobile NPUs. StepPack batches projections by step to share weights. Its pipeline transfers and prepares the next block while the NPU multiplies the current one. RoundKV groups queries by round and writes KV entries in the attention kernel's native layout for direct reads. TileCheck uses spare rows in the output projection to check intermediate drafts and correct errors early. We evaluate all 27 combinations of three commercial phones, three looped models, and three benchmarks. Under the same speculative strategy, LOON delivers 1.31 to 3.94 times the decode throughput of the fastest baseline in each configuration, with no statistically significant accuracy loss and lower estimated energy per request.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Zhe Dong, Guanyu Cai, Jiliang Wang
- 发布：2026-12-03；更新：2026-12-03
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
