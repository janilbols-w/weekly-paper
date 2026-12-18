---
title: "Keep Feeding: Accelerating AI Agents via Rolling-Horizon Action Speculation"
description: "Large language model (LLM)-based agents typically solve tasks through sequential decision processes, repeatedly observing context and reasoning about the next action."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.20946) · [PDF](https://arxiv.org/pdf/2612.20946)

## 一句话摘要

Large language model (LLM)-based agents typically solve tasks through sequential decision processes, repeatedly observing context and reasoning about the next action.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model (LLM)-based agents typically solve tasks through sequential decision processes, repeatedly observing context and reasoning about the next action. Speculative planning (SP) accelerates this process by drafting and executing multiple actions in parallel, but the SP and dynamic SP baselines remain round-based, starting the next iteration only after the current action batch has been verified. Although dynamic-horizon SP methods trade off short-horizon action starvation against long-horizon mismatch-induced waste, they still decide how many actions to draft per round rather than when to generate new candidates, leaving cross-round parallelism underexploited. In this paper, we introduce RH-Spec, a Rolling-Horizon action Speculation scheduler that replaces isolated speculation rounds with a temporal rolling window and spatial branch-list rescue to enhance draft-verify overlap. The rolling window lets a faster draft model advance through consecutive candidates while adapting the window size based on recent verifier feedback. Moreover, to enable quick recovery after draft-verify mismatches, RH-Spec prepares multiple alternative speculative branches at each lookahead position in the rolling window, with the branch budget controlled by a cost-aware multi-armed bandit. Our empirical evaluations demonstrate that RH-Spec achieves the lowest average normalized latency across four agent setting-model combinations, reducing latency over SP (k = 2) by 32.5%, 16.5%, 34.0%, and 19.5%, respectively. Ablations show that rolling refill reduces latency by 1.2%-7.5% for fixed-horizon SP and by 8.3%-25.4% for RH-Spec with branch-list rescue, relative to their respective round-based variants.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: draft model
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ziyu Cheng, Chang Han, Mingyan Li, Songtao Guo, Wenhan Yu, Ying Zhou
- 发布：2026-12-15；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
