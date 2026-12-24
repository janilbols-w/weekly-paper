---
title: "When Does Waiting Save Energy in Interactive LLM Serving?"
description: "An LLM gateway can protect ongoing replies from a long prompt by sending it to an idle GPU."
---

**评分：43/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.36686) · [PDF](https://arxiv.org/pdf/2612.36686)

## 一句话摘要

An LLM gateway can protect ongoing replies from a long prompt by sending it to an idle GPU.

## 为什么值得关注

待编辑增强。

## 摘要原文

An LLM gateway can protect ongoing replies from a long prompt by sending it to an idle GPU. But doing so on every rejection can spread light traffic across the pool. When does it pay to wait? Observable Slack Reservation (OSR) uses token receipt times to estimate how much delay each stream can absorb and dispatch order to check prompts still awaiting a first token. If no busy replica qualifies, OSR can wait briefly and check again before using an idle GPU. We varied admission and waiting independently. On six Qwen windows at load 0.5 on four A800s, replacing a concurrency cap of 16 with resident checks cost 40.45 Wh more per replay with immediate idle dispatch but saved 42.14 Wh with waiting. This reversal held in all 18 four-arm blocks spanning two caps, nine trace starts and loads of 0.3 and 0.5. With equal waiting allowances on the Conversation trace at load 0.5, OSR saved 6.46% on Qwen and 7.36% on Llama over the cap of 16 on four A800s. On eight A800s with twice the target work, within-pool savings were 10.88% and 7.77%. In all 21 pairs, a larger fraction of each class met both latency targets. Against a phase-count rule at load 0.5, OSR saved energy in 15 of 18 pairs but increased interactive p99 time to first token in all 18, by 72 ms on average. At load 0.7 on four GPUs, Llama used 0.45% more energy under OSR than under the cap of 16.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Hanbo Ma, Zhongguo Li, Zezhi Tang, Zhengtao Ding
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
