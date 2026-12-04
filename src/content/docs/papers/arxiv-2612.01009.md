---
title: "Direct, Proxy, or Joint? Tracing Compression-Induced Fairness Drift in LLMs with Harsanyi Interactions"
description: "Large language models (LLMs) are quantized or pruned before deployment, and a compressed model ships if its accuracy barely changes."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](http://arxiv.org/abs/2612.01009v1) · [PDF](https://arxiv.org/pdf/2612.01009v1)

## 一句话摘要

Large language models (LLMs) are quantized or pruned before deployment, and a compressed model ships if its accuracy barely changes.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) are quantized or pruned before deployment, and a compressed model ships if its accuracy barely changes. For tabular decisions such as recidivism prediction, standard fairness tests do not close this gap: the same compressed model can look fairer under a group-parity test and less fair under an attribute-swap test. We present FairDrift, which treats input attributes as players in a cooperative game and uses Harsanyi interactions to trace a fairness change to the attribute combinations behind it. With four prompts per record, FairDrift splits the change into three routes: sensitive attributes alone, task attributes acting as proxies, and both jointly. We show that swap-based tests cannot see the proxy route. Across 69 accuracy-passing model-dataset pairs from 3 LLM families, proxy drift outweighs sensitive drift in 55% of pairs, a noise-controlled Pair Ledger pinpoints the few attribute terms behind a change (such as age $\times$ race) with almost no false alarms on unchanged models, and models whose group parity barely moves still flip up to 9.7% of full-test decisions.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 8 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: compressed model
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Lingfeng Zhang, Min Zhang
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv；Venue：未确认
- 代码：[https://github.com/LingfengZhang98/FairDrift](https://github.com/LingfengZhang98/FairDrift)
- 阅读深度：metadata
