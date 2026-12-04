---
title: "How Do Recurrent and Attention Layers Divide Labor in Hybrid Language Models?"
description: "Hybrid language models stack linear recurrent layers with sparse global attention to reduce KV-cache memory."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.01267) · [PDF](https://arxiv.org/pdf/2612.01267)

## 一句话摘要

Hybrid language models stack linear recurrent layers with sparse global attention to reduce KV-cache memory.

## 为什么值得关注

待编辑增强。

## 摘要原文

Hybrid language models stack linear recurrent layers with sparse global attention to reduce KV-cache memory. In associative-recall probes on controlled hybrids and Qwen3.5, upstream RNNs carry context via local shifts and recurrent state transport to assemble target keys, while global attention handles matching and copying. Removing a shared residual-stream mean reduces block-averaged key bias and recurrent state offsets. In our five-seed Web+Python comparison, scalar decay with ShortConv-2 + Q-Split achieves the lowest distant-code perplexity. HybridGDN-FLA uses bilateral Ruiz scaling to reduce recurrent state storage from 48.0 to 12.4 MiB while retaining 98.78% and 98.80% macro top-1 next-token agreement with uncompressed Qwen3.5-4B and 9B on fixed inputs. Extending the codec to centered attention keys and values reduces the joint state-KV payload per 2K tokens by factors of 3.7 to 5.0 in the tested configuration. Code is available at https://github.com/ckpassenger/hybrid-gdn-fla

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Ke Cheng, Xin Xu, Yixiao Chen, Yuan Wang, Yue Liu, Jun Zhang, Jie Jiang, Zhouchen Lin
- 发布：2026-12-01；更新：2026-12-03
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/ckpassenger/hybrid-gdn-fla](https://github.com/ckpassenger/hybrid-gdn-fla)
- 阅读深度：metadata
