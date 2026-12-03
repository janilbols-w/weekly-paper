---
title: "Emotion-Disentangled Memory Management Framework for LLM Agents"
description: "Large Language Models (LLMs) and memory system agents have become essential for long-term conversational interactions."
---

**评分：49/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.01725) · [PDF](https://arxiv.org/pdf/2612.01725)

## 一句话摘要

Large Language Models (LLMs) and memory system agents have become essential for long-term conversational interactions.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large Language Models (LLMs) and memory system agents have become essential for long-term conversational interactions. However, existing LLM-based conversational agents typically treat emotional information as general contextual tokens, resulting in uniform memory processing that dilutes personalization and undermines user trust. To bridge this gap, we propose an \textbf{E}motion-Disentangled \textbf{M}emory \textbf{M}anagement Framework for LLM \textbf{A}gents (\textbf{EMMA}). First, we introduce an \textbf{A}ffective \textbf{R}outing \textbf{G}ate Network (\textbf{ARG-Net}) that decouples memory encoding into two distinct routes: an affective route preserving sentiment polarity and intensity, and a contextual route capturing factual event progress. This disentanglement prevents emotional decay during memory consolidation. Second, we design a dynamic information maintenance and archival module that continuously updates high-frequency memories while offloading low-frequency information into long-term storage. To balance speed and accuracy, we propose a two-stage hybrid retrieval method that jointly accesses memories across both high-frequency memory pools and low-frequency vector databases. We evaluate our framework on EvoEmo and HLME datasets across five core metrics. Results show consistent superiority over state-of-the-art baselines in effectiveness and efficiency, with over 10\% gains in emotional recall, personalization alignment, and dialogue consistency.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 8 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: memory management, offloading
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Peng Liu, Jihao Zhao, Zhen Tao, Yansong Zhang, Cuiping Li, Suyun Zhao, Zhiyu Li, Hong Chen
- 发布：2026-12-02；更新：2026-12-02
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
