---
title: "Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context Speculative Decoding"
description: "Speculative decoding accelerates large language model inference by pairing a lightweight drafter with parallel target verification."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.47059) · [PDF](https://arxiv.org/pdf/2612.47059)

## 一句话摘要

Speculative decoding accelerates large language model inference by pairing a lightweight drafter with parallel target verification.

## 为什么值得关注

待编辑增强。

## 摘要原文

Speculative decoding accelerates large language model inference by pairing a lightweight drafter with parallel target verification. In long-context scenarios, high acceptance depends on distant context, creating a memory-context trade-off: O(1) sliding-window drafters discard long-range evidence, whereas full-history drafters maintain an O(L) key-value (KV) cache that crowds out concurrent GPU requests or requires host offloading. To resolve this trade-off, we introduce BIFOCAL, which keeps an O(1) private ring for nearby tokens and reads distant KV directly from the target cache using one target layer as a parameter-free selector. For multi-head latent attention (MLA) targets, an MLA BIFOCAL drafter shares one compressed layout across near and far states. However, MLA drafting can increase compute-bound overhead at large batch sizes, and unaligned near-far KV mixing works only on MLA targets: on grouped-query attention (GQA) targets, combining independent private and target KV in one softmax starves final-layer far attention. To enable GQA drafting, we introduce BIFOCAL-ANCHOR, which aligns near and far subspaces via learned local residuals on the target KV basis. At 128K tokens, both designs cut private draft KV by over 99.6% without host offload. On LongCat-Flash-Lite, BIFOCAL achieves the highest acceptance across five long-context retrieval and agent benchmarks and serves 96 concurrent 64K-128K requests faster than host-offloaded HiDraft. On Qwen3-4B/8B, BIFOCAL-ANCHOR delivers strong long-context acceptance across eight benchmarks and higher concurrent 128K inference efficiency.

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

- taxonomy keywords: speculative decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jikai Wang, Mingliang Zhang, Haolin Chu, Zixv Jiang, Tianyu Liu, Jiacheng Li, Jianchao Tan, Fengcun Li, Jiaqi Zhang, Kefeng Zhang, Yuchen Xie, Xunliang Cai
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
