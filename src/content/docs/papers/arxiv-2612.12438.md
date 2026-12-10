---
title: "Unlocking Agentic AI for Autonomous Accelerator Tuning and Complex Task Orchestration: Experimental Demonstration of New Capabilities Across Three Facilities"
description: "Autonomous AI agents built on large language models have begun to carry out scientific work, but they are not generally trusted to control large experimental facilities, such as particle accelerators."
---

**评分：39/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.12438) · [PDF](https://arxiv.org/pdf/2612.12438)

## 一句话摘要

Autonomous AI agents built on large language models have begun to carry out scientific work, but they are not generally trusted to control large experimental facilities, such as particle accelerators.

## 为什么值得关注

待编辑增强。

## 摘要原文

Autonomous AI agents built on large language models have begun to carry out scientific work, but they are not generally trusted to control large experimental facilities, such as particle accelerators. At accelerators, online optimizers are available in many control rooms and have been demonstrated on well-defined tuning problems. But the work around each run is still manual. An operator judges the machine state, chooses the task, sets variables, constraints, algorithm and hyperparameters, and decides what to do with the result. So these tools are used less than they could be. We call this the "orchestration gap." We close it by giving these decisions to an agent built with the Osprey framework, in which a large language model calls tools. The agent drives optimizers, and an operator approves each plan first. We tested the same software stack on a different task at each of three facilities. At LCLS, the agent chose algorithms and hyperparameters and extended the tuning step by step to quadrupoles along the linac, increasing the FEL pulse intensity. At FACET-II, it ran the injector start-up tasks in sequence and decided after each one whether to repeat it, completing start-up faster than operators typically do. At the ALS, it assessed whether the injector needed tuning, then planned and carried out a refinement of the RF phases that increased the transfer-line charge. In each case, beam quality and tuning speed were comparable to or better than operator-level performance.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Gianluca Martino, Zhe Zhang, Zihan Zhu, Ryan Roussel, Zack Buschmann, Sean Gasiorowski, Juan Pablo Gonzalez-Aguilera, Kirk Iliev, Dylan Kennedy, Samuel Klein, Simon C. Leemann, Ryan Loney, Aaron Reed, Thorsten Hellert, Daniel Ratner, Auralee L. Edelen
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
