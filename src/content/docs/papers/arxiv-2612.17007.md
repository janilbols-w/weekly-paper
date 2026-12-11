---
title: "Deadline-Aware LLM-Assisted Task Offloading for Multi-access Edge Computing"
description: "Large language models (LLMs) are emerging as flexible decision modules for complex orchestration tasks and have recently been applied to task offloading in Multi-access edge computing (MEC)."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](http://arxiv.org/abs/2612.17007v1) · [PDF](https://arxiv.org/pdf/2612.17007v1)

## 一句话摘要

Large language models (LLMs) are emerging as flexible decision modules for complex orchestration tasks and have recently been applied to task offloading in Multi-access edge computing (MEC).

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) are emerging as flexible decision modules for complex orchestration tasks and have recently been applied to task offloading in Multi-access edge computing (MEC). However, their inference latency remains a major challenge in delay-constrained systems, where decisions must be generated before the controller deadline. This paper proposes a deadline-aware LLM-assisted task-offloading framework that explicitly incorporates controller response time into the MEC orchestration loop. The framework supports both prompt-only and fine-tuned LLM controllers. A runtime safety layer checks controller deadlines and triggers fallback execution whenever an LLM response is late. To assess deployability, we introduce an on-time response metric that measures whether controller outputs are generated within the required control deadline. Simulation results show that the proposed framework enables LLM-assisted task orchestration without violating control-time constraints, while the fine-tuned controller improves task-level performance and output reliability compared with prompt-only LLM control. The results further demonstrate that fallback usage increases under tighter controller deadlines, allowing the system to preserve timely orchestration even when LLM inference cannot satisfy the control budget.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: offloading
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Danial Shafaie, Masoud Sadeghian, Lazaros Liatsas, Angelos Antonopoulos, Mario Garcıa-Lozano, Elli Kartsakli
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
