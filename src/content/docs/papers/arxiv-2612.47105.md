---
title: "EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots"
description: "Computer-use agents (CUAs) alternate between multimodal LLM calls and post-action waits for the graphical interface to update."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.47105) · [PDF](https://arxiv.org/pdf/2612.47105)

## 一句话摘要

Computer-use agents (CUAs) alternate between multimodal LLM calls and post-action waits for the graphical interface to update.

## 为什么值得关注

待编辑增强。

## 摘要原文

Computer-use agents (CUAs) alternate between multimodal LLM calls and post-action waits for the graphical interface to update. Existing CUAs generate repetitive outputs during decoding and rely on fixed post-action delays, making them inefficient and leaving the GPU underutilized. To address these bottlenecks, we introduce EchoCUA, a lossless acceleration system that reuses earlier responses to accelerate decoding and repurposes post-action waits for speculative early inference. During decoding, EchoCUA merges candidate continuations retrieved from earlier responses with those from a lightweight draft model into a speculation tree verified in a single forward pass. After each action, EchoCUA uses adaptive visual stabilization to release screenshots promptly while concurrently prefilling shared context and launching speculative inference on candidate screenshots. Experiments on OSWorld and MobileWorld show that EchoCUA achieves a 1.55x-3.09x decoding speedup and reduces end-to-end task time by 39.7-53.8% over the autoregressive baseline while preserving task success rate.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: draft model
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Xiangru Jian, Zhiang Wu, Lingwei Gu, Wei Pang, Jimmy Lin, Hong Zhang
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
