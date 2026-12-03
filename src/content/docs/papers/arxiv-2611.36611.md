---
title: "Iris Content Guard: Conversation Review at Scale"
description: "Teams that review logged conversations between users and AI assistants need a classifier that catches policy violations without flooding reviewers with safe content, at a cost low enough to run over large volumes of logs."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.36611) · [PDF](https://arxiv.org/pdf/2611.36611)

## 一句话摘要

Teams that review logged conversations between users and AI assistants need a classifier that catches policy violations without flooding reviewers with safe content, at a cost low enough to run over large volumes of logs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Teams that review logged conversations between users and AI assistants need a classifier that catches policy violations without flooding reviewers with safe content, at a cost low enough to run over large volumes of logs. We introduce Iris Content Guard (ICG), an open-weight safety classifier that scores user requests and assistant responses across 14 harm categories in a single forward pass, reading no policy prompt and generating no text. We built ICG by pruning an in-house mixture-of-experts language model to 18 layers (28.7B total parameters, 3.2B active per token) and fine-tuning it on labeled conversations and soft targets distilled from a larger teacher model. Because ICG outputs continuous scores rather than written verdicts, teams can set a threshold to match their false-positive budget. On our Iris Safety Evaluations (ISE) benchmark, ICG achieves higher F1 than all seven open safeguard and general-purpose models we tested, reaching 88.8% on requests and 89.0% on responses while using about 2 to 14 times less compute per item. When each model may flag at most 5% of safe items, ICG catches 78.6% of harmful requests and 93.2% of harmful responses, ahead of 66.1% and 65.7% for the next best models; prompted reasoning models drop sharply under this limit because their verdict probabilities cluster near 0 or 1. Across ten public safety benchmarks filtered for agreement with our policy, ICG leads all specialized classifiers and matches much larger reasoning models at a fraction of their compute. We release ICG's weights under the Apache 2.0 license.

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

- taxonomy keywords: pruning
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Anaelia Ovalle, Drew Proud, Mart Bakler, Christopher Grimm, Shomik Jain, Ben Batten, Nick Fram
- 发布：2026-11-30；更新：2026-12-02
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
