---
title: "How Do RNNs and Transformers Divide Labor in Hybrid Language Models?"
description: "Hybrid language models interleave linear RNNs with global attention to reduce KV-cache memory."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.01267) · [PDF](https://arxiv.org/pdf/2612.01267)

## 一句话摘要

Hybrid language models interleave linear RNNs with global attention to reduce KV-cache memory.

## 为什么值得关注

待编辑增强。

## 摘要原文

Hybrid language models interleave linear RNNs with global attention to reduce KV-cache memory. Across controlled pretraining and Qwen3.5 retrieval probes, upstream RNNs compose disambiguated keys by chaining local shifts (lag-1) with cross-chunk state transport (lag-0), and global attention reads the corresponding values. A reduced optimization model shows that a fast recurrent shortcut weakens the training signal to the cross-layer circuit and raises the local shift strength needed to destabilize the unformed circuit. Scalar-gated ShortConv-2 with query splitting achieves the lowest distant code perplexity in our five-seed comparison, and state probes associate lower-energy recurrent modes with multi-hop retrieval. HybridGDN-FLA pairs bilateral Ruiz equilibration with single-pass updates, reducing recurrent state storage from 48.0 to 12.4 MiB while retaining 98.78% and 98.80% macro top-1 next-token agreement with uncompressed Qwen3.5-4B and 9B, respectively, on fixed inputs from five domains. Code is available at https://github.com/ckpassenger/hybrid-gdn-fla

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Ke Cheng, Xin Xu, Yixiao Chen, Yuan Wang, Yue Liu, Jun Zhang, Jie Jiang, Zhouchen Lin
- 发布：2026-12-02；更新：2026-12-02
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/ckpassenger/hybrid-gdn-fla](https://github.com/ckpassenger/hybrid-gdn-fla)
- 阅读深度：metadata
