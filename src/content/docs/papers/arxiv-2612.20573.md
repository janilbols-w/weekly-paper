---
title: "Do Linear Layers Really Remember? Disentangling Recurrent Memory from Softmax Free-Riding in Hybrid LLMs"
description: "Hybrid language models interleave recurrent linear layers with few softmax layers, cutting key-value (KV) cache memory by three quarters to preserve long-context accuracy."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.20573) · [PDF](https://arxiv.org/pdf/2612.20573)

## 一句话摘要

Hybrid language models interleave recurrent linear layers with few softmax layers, cutting key-value (KV) cache memory by three quarters to preserve long-context accuracy.

## 为什么值得关注

待编辑增强。

## 摘要原文

Hybrid language models interleave recurrent linear layers with few softmax layers, cutting key-value (KV) cache memory by three quarters to preserve long-context accuracy. Yet existing standard evaluations leave one question untested: whether linear layers support standalone prefix retrieval or rely on retained softmax caches. Evaluating causal prefix isolation across eight distilled 75%-hybrid Qwen3-4B models and pretrained Qwen3.5-4B and Granite-4.0-H-Micro shows every model drops to zero standalone exact recall when softmax prefix caches are masked despite strong intact-cache accuracy. We attribute this to softmax free-riding in 75%-linear hybrids, alongside coupled path dependence in 90%-linear Granite and correlated-key cross-talk. To address this, we introduce the Covariance-Whitened Key Delta Network (CW-KDN), which allocates an online precision state across U-shaped intake and hub layers via a chunk-parallel Cholesky-Woodbury solver with cross-chunk adjoints and bounded step sizes, and Full-KV-to-Recurrent Disentangled Distillation (FK2R), which masks softmax prefixes under selective-plasticity dual-horizon anchoring. Under matched distillation, CW-KDN beats baselines at one quarter KV cache while cutting 64K memory and prefill latency below native attention. After FK2R, CW-KDN unlocks 85.2% 16-fact recall and 87.5% prefix with 75.0% 7-digit 8K RULER transfer while lifting perplexity, MMLU, and GSM8K. Our code is available at https://anonymous.4open.science/r/CW-KDN-BFFC.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Qi Lu, Shiyan Tong, Shujie Li, Sen Li, Likun Shi, Xiaolong Jiang
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
