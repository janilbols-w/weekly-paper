---
title: "Do Loops Count as Reasoning Steps? On the Nature of Recurrence in Pretrained Looped Language Models"
description: "Looped language models scale test-time computation by repeatedly applying a shared block of Transformer layers."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.25599) · [PDF](https://arxiv.org/pdf/2612.25599)

## 一句话摘要

Looped language models scale test-time computation by repeatedly applying a shared block of Transformer layers.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped language models scale test-time computation by repeatedly applying a shared block of Transformer layers. What does each loop compute in a pretrained language model? We examine the next-token predictions and hidden states of open-weight models after each loop and intervene on the hidden states. We find that loops do not generally correspond one-to-one to reasoning steps. A later loop refines an existing prediction far more often than it changes it: in every model it keeps the top-ranked token and raises its probability for 42\% to 68\% of generated tokens and replaces it for 3\% to 22\%. Gains in reasoning accuracy saturate near the default loop count, and the most likely next token stabilizes whether the hidden state converges, drifts, or cycles. Late loops still build representations for later tokens, which non-looped models build in their early layers. In our experiments, extending a chain of thought (CoT) raises reasoning accuracy more than adding loops at matched compute. Recurrence remains effective when reasoning length is constrained, and it allows the model to generate fewer tokens without losing accuracy. As predictions stabilize early, speculative decoding from early loops reduces latency, and cross-loop KV sharing increases throughput under a memory limit.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Siqi Zhu, Zhanyang Jin, Suozhi Huang, Jiaxuan You
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
