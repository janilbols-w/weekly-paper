---
title: "iMS Priority: A Resilient Scheduler for Chains of Intelligent Microservices"
description: "An LLM agent turns one user request into a chain of dependent model calls: a ReAct loop, a tree search, a multi-turn conversation."
---

**评分：38/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.29803) · [PDF](https://arxiv.org/pdf/2612.29803)

## 一句话摘要

An LLM agent turns one user request into a chain of dependent model calls: a ReAct loop, a tree search, a multi-turn conversation.

## 为什么值得关注

待编辑增强。

## 摘要原文

An LLM agent turns one user request into a chain of dependent model calls: a ReAct loop, a tree search, a multi-turn conversation. Serving engines still schedule each call as an independent request, and schedulers that look across calls rank an agent only by the service it has already received. We view the design patterns inside an agent as Intelligent Microservices: each is invoked by a prompt, keeps state in the KV cache, and follows a characteristic computation rhythm, the way its remaining work changes as it runs. iMS reads that rhythm from the structure of the running call graph with a meta-trained graph encoder and orders requests in a multi-level feedback queue whose levels come from the predicted remaining time of the agent's pattern. A bounded TD3 residual, trained with a slowdown reward that charges an agent for its own waiting and for the delay it inflicts on others, shifts each agent by at most one level. All learning runs in a control plane beside the engines, off the token-generation path, so inference cannot add latency to decoding. We implement iMS in vLLM and evaluate it on Qwen3-4B with four GPUs against stock vLLM scheduling and the Autellix multi-level queue on a mixed load of Chat, ReAct and LATS agents. We also test serving without declared agent types, a transfer to a larger model, and the headroom left to an oracle that knows every agent's remaining time. Beyond gains in latency, iMS opens a broader agenda: pattern-level service objectives, elastic placement and scaling of agent workloads, resilience to failures and load spikes, and a reusable abstraction layer between agent frameworks and inference infrastructure.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Sajad H. Al Hamada (University of Washington), Arvind Krishnamurthy (University of Washington), Dongfang Zhao (University of Washington)
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
