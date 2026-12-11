---
title: "vCheck: Formally Verified Checkpointing for LLM Training"
description: "Large-scale LLM training jobs run across thousands of accelerators for weeks."
---

**评分：41/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](http://arxiv.org/abs/2612.15803v1) · [PDF](https://arxiv.org/pdf/2612.15803v1)

## 一句话摘要

Large-scale LLM training jobs run across thousands of accelerators for weeks.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large-scale LLM training jobs run across thousands of accelerators for weeks. Link flaps, hardware faults, and software crashes can routinely interrupt them. To avoid restarting from scratch, a job periodically checkpoints its state and resumes from the most recent snapshot after a failure. To checkpoint frequently without stalling training, recent checkpointers are asynchronous: they save a checkpoint while training keeps running. This concurrency is where bugs hide. Such bugs are dangerous because an incorrect checkpoint restores without any error, so the job silently trains an incorrect set of model weights. Conventional testing cannot rule them out, because a bounded number of test cases cannot cover every interleaving and crash point. We present vCheck, the first formally verified checkpointer for LLM training. vCheck verifies the efficient, asynchronous design instead of falling back to a synchronous one, which is arguably easier to verify. It isolates the checkpointer from the training stack through a narrow byte-level interface, and its machine-checked proof in Lean covers the Go code that actually runs as part of the asynchronous checkpointer. The proof guarantees that recovery returns a checkpoint such that resuming the crashed job from this checkpoint leads to the same output as a crash-free run. The proof also uncovered bugs in vCheck that extensive testing could have missed. On four models of up to 13 billion parameters, vCheck checkpoints every iteration while keeping the training throughput of dense models within 2% of a run without checkpointing, and it matches or outperforms three state-of-the-art checkpointers, none of which is verified. vCheck will be open-sourced.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint, checkpointing
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Qinyu Xu, Jinkun Geng, Weiyang Wang, Anirudh Sivaraman
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
