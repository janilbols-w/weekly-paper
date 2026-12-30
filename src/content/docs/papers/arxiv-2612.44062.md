---
title: "Characterizing and Exploiting Dispatch Regimes in Heterogeneous On-Device LLM Inference"
description: "As embedded systems such as robots and field equipment run language models on heterogeneous on-device platforms, it is difficult to decide which processors execute each request."
---

**评分：42/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.44062) · [PDF](https://arxiv.org/pdf/2612.44062)

## 一句话摘要

As embedded systems such as robots and field equipment run language models on heterogeneous on-device platforms, it is difficult to decide which processors execute each request.

## 为什么值得关注

待编辑增强。

## 摘要原文

As embedded systems such as robots and field equipment run language models on heterogeneous on-device platforms, it is difficult to decide which processors execute each request. The optimal execution path changes with request length, energy-delay preference, and operating conditions. However, the existing dispatchers select processors from input length alone or predict output length by a fixed rule. This causes the platform to use unsuitable processors or spend latency and energy on predictions that do not change the path. To address this problem, we characterize which information decides the execution path, and propose a regime-aware dispatcher that reads the path from an offline map and predicts output length only where it could be worth the cost. The relative delay and energy of two processors determine where output length matters. On a Jetson AGX Orin and an x86 host with a Mobilint NPU, the preference alone decides the path in 67% of the evaluated cases. Profiles at four length combinations already exclude all of these cases and retain every case in which the full profiles show no fixed path within 1% of the per-request optimum. On these platforms, the dispatcher keeps total cost under every evaluated preference within about 3.6% of the per-request optimum, versus 8.7% for the best fixed path, in trace-based evaluation with active energy, controlled output lengths, and input-length KV-cache transfer. The gain is larger for the initial delay than for the completion delay, where predictions are inexpensive but rarely improve path selection.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Seongjin Yun, Gunju Park, Seungtae Hong, Youjin Kim, Jeong-Si Kim
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
