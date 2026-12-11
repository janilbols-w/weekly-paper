---
title: "Authorizing Agent Tool Calls on Clean Model State"
description: "Large language model (LLM) agents read emails, documents, and web pages written by third parties, and then call tools, such as sending email or transferring money, with the user's authority."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.15274) · [PDF](https://arxiv.org/pdf/2612.15274)

## 一句话摘要

Large language model (LLM) agents read emails, documents, and web pages written by third parties, and then call tools, such as sending email or transferring money, with the user's authority.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model (LLM) agents read emails, documents, and web pages written by third parties, and then call tools, such as sending email or transferring money, with the user's authority. Instructions hidden in that content, known as indirect prompt injection, can turn these tool calls against the user. Defenses built into agent frameworks add the framework to the trusted computing base, and their rules force a hard choice. They block valid calls after the first untrusted read, ask the user about every call, or let a model judge each call over text the attacker controls. We observe that a tool call can be authorized on the model state from before the session read any untrusted data. Untrusted data may shape when the agent acts and what it writes, while the targets of a call, such as an email recipient or a file path, can be checked against the user's request alone. We build Escrow, a reference monitor in the LLM serving layer below untrusted agent frameworks. Escrow tags every input token with its source and holds each side-effecting call once the session has read untrusted data. It runs the call when a fork of the clean state names the same targets, and asks the user otherwise. The checks use token-level calls that serving engines already provide, so one controller runs unchanged on stock SGLang, vLLM, and llama.cpp. Optional engine extensions keep the clean state in GPU memory without deadlocks under memory pressure and let auditors replay each release decision. On the AgentDojo and AgentDyn benchmarks, including adaptive attacks, Escrow completes as many tasks as asking the user about every call, runs no attacker-supplied target without approval, and asks the user 15% to 19% less often. While the saved state fits in GPU memory, its throughput stays within 12% of the strongest tuned serving baseline.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Xu Zheng, Shouwei Gao, Chao Shi, Zhuomin Chen, Weidong Zhu, Wenqian Dong, Mo Sha, Wei Cheng, Dongsheng Luo
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
