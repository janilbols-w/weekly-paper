---
title: "Impossible Requests: Eliciting Library Hallucinations in Python Code"
description: "Hallucinations remain an unsolved problem in code generation."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](https://arxiv.org/abs/2612.47694) · [PDF](https://arxiv.org/pdf/2612.47694)

## 一句话摘要

Hallucinations remain an unsolved problem in code generation.

## 为什么值得关注

待编辑增强。

## 摘要原文

Hallucinations remain an unsolved problem in code generation. Studying them is difficult because repeated runs of the same prompt do not produce hallucinations consistently. To address this, we explore methods for finding recurring real-world scenarios that lack real or practical solutions, making them impossible for an LLM to solve. We use three methods that vary the LLM's input and observe whether this increases the hallucination rate. In current code benchmarks, state-of-the-art models hallucinate 3.2\% of the time. Using our strategies, we can triple this rate, even in larger models. Analysis shows that while not all of our examples are truly impossible, enough are to frequently elicit hallucinations. Our methods and resources will enable new, systematic investigations of hallucinations related to library use in code, which could in turn lead to solving the problem. Our code and dataset are available: https://github.com/SAIPLL/Impossible-Requests.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: code generation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Clarissa Miranda-Pena, Andrew Reeson, C\'ecile Paris, Josiah Poon, Jonathan K. Kummerfeld
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/SAIPLL/Impossible-Requests](https://github.com/SAIPLL/Impossible-Requests)
- 阅读深度：metadata
