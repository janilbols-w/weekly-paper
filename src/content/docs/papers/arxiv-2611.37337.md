---
title: "Beyond Link Quality: Congestion-Aware Sequential Offloading of Robot VLM Inference over Private 5G"
description: "Robots need vision-language models (VLMs) to describe and evaluate their surroundings."
---

**评分：44/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2611.37337) · [PDF](https://arxiv.org/pdf/2611.37337)

## 一句话摘要

Robots need vision-language models (VLMs) to describe and evaluate their surroundings.

## 为什么值得关注

待编辑增强。

## 摘要原文

Robots need vision-language models (VLMs) to describe and evaluate their surroundings. However, VLM inference on embedded devices is slow and energy-intensive, which motivates offloading to private 5G multi-access edge computing (MEC) servers and micro data centers (MDCs). Existing policies weigh energy, latency, and the link for a single task, so they miss that model compute decides whether link degradation or server load matters, and that each choice changes the modem's radio resource control (RRC) state and later costs. Measurements of object detection, pose estimation, and tiny and small VLMs in three power modes on a real 5G standalone (SA) MEC testbed show that, without server load, requests fall into local-favored, state-dependent, and offload-favored regimes. Link degradation changes decisions only in the state-dependent regime, whereas server load does so even for the small VLM. We formulate a constrained Markov decision process (MDP) in which the fixed violation penalty acts as a Lagrange multiplier. We then show that a myopic policy without exploration can become trapped in local execution under RRC power-saving. Our PPO-based congestion-aware sequential offloading policy observes the link metrics, task compute, power mode, RRC state, and server load. Its reward combines board energy, per-type latency violations, and LLM-judged answer quality. In simulated replays of field drives, it cuts the violation rate under server load from 40.4% (SW-UCB) to 23.6%. On the real device in MAXN, where the local model meets the constraints, it cuts the violation rate from 47.1% to 1.4% (mean over four seeds) at slightly lower long-question quality. Offloading VLMs to shared edge servers therefore requires observing the model compute, power mode, and server load together with the link and the modem state.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: offloading
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Hyeju Shin, Jusung Kang, Gicheol Wang, Ryangsoo Kim, Jaein Kim, Hark Yoo
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
