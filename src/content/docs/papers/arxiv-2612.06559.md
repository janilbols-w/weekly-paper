---
title: "Nacra: Toward Large-Scale, Open-Source Infrastructure for Agent Evaluation and RL Environments"
description: "Open-source infrastructure for model serving (vLLM, SGLang) and distributed reinforcement learning (verl, OpenRLHF, AReaL, slime) has matured rapidly, yet the layer that executes interactive agent environments at scale - scheduling trials across heterogeneous compute and sandboxes, separating infrastructure faults from model failures, versioning tasks, preve"
---

**评分：38/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.06559) · [PDF](https://arxiv.org/pdf/2612.06559)

## 一句话摘要

Open-source infrastructure for model serving (vLLM, SGLang) and distributed reinforcement learning (verl, OpenRLHF, AReaL, slime) has matured rapidly, yet the layer that executes interactive agent environments at scale - scheduling trials across heterogeneous compute and sandboxes, separating infrastructure faults from model failures, versioning tasks, preve

## 为什么值得关注

待编辑增强。

## 摘要原文

Open-source infrastructure for model serving (vLLM, SGLang) and distributed reinforcement learning (verl, OpenRLHF, AReaL, slime) has matured rapidly, yet the layer that executes interactive agent environments at scale - scheduling trials across heterogeneous compute and sandboxes, separating infrastructure faults from model failures, versioning tasks, preventing credential leaks, and converting raw trajectories into queryable training data - remains ad hoc. We present Nacra, a lightweight, open-source (Apache 2.0) control plane that decouples large-scale agent evaluation and RL rollout generation from GPU inference and training. A single deterministic control-plane service backed by an append-only, hash-chained event log owns all run state, serving human operators (CLI/HTTP) and AI coding agents (MCP) under uniform server-enforced permissions and human-only approval gates. Nacra delegates placement, qualification, and reward-hacking audit rules to user-written CEL policies and MCP-connected LLM judges, guarantees that infrastructure faults, voided exploits, and stale runs never carry numeric rewards, tracks task edits at the subtree level to invalidate only affected evidence, and packs secret-scrubbed rollouts into seekable compressed archives with content-addressed deduplication and a rebuildable Parquet/DuckDB catalog. In sustained stress tests and security audits, Nacra sustains 344 trials/min on a single control-plane process, passes a 2,144-call authorization audit with zero mismatches, cuts rollout storage by 5.6x (and per-token logprobs by 16.4x), reaches a first passing trial in 15.4 s for new users, and ships native built-in adapters for Harbor, OpenEnv, and NeMo Gym.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: model serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yuan Gao, Junnan Li, Yongzhe Kindred Yi, TianMing Sha, Yanchuan Tang, Anhao Li, Ziqi Liu, Zhaoting Sun, Zeren Yang
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
