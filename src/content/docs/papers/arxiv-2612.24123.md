---
title: "Obliviousness is Bliss"
description: "As AI models scale to nearly trillions of parameters, distributed training has become increasingly communication-bound, requiring terabits of bandwidth per accelerator."
---

**评分：39/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.24123) · [PDF](https://arxiv.org/pdf/2612.24123)

## 一句话摘要

As AI models scale to nearly trillions of parameters, distributed training has become increasingly communication-bound, requiring terabits of bandwidth per accelerator.

## 为什么值得关注

待编辑增强。

## 摘要原文

As AI models scale to nearly trillions of parameters, distributed training has become increasingly communication-bound, requiring terabits of bandwidth per accelerator. Circuit-switching has emerged as a cost-feasible way to meet these bandwidth demands, especially since AI training induces predictable traffic. Existing circuit-switched designs therefore configure circuits to match the workload, but are constrained by the number of circuits available at each accelerator, requiring significant optimization overhead. We take the opposite position, presenting the first systematic evaluation of oblivious reconfigurable networks (ORNs) -- which cycle through a fixed, workload-independent circuit schedule -- for modern training workloads. Using packet-level simulations of training for several recent models, we show that a round-robin circuit schedule with two-hop Valiant load balancing matches or outperforms workload-optimized designs. Despite being completely oblivious to traffic, this design improves cost efficiency over both traditional packet-switched and existing circuit-switched network designs. We base our evaluations on a practically demonstrated circuit reconfiguration delay of microseconds, showing that a simple, oblivious reconfigurable network can provide an efficient and deployable alternative to complex workload-tailored designs. We develop a performance model explaining our results, highlighting key advantages and bottlenecks compared to existing designs.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distributed training
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Keting Chen, Nitika Saran, Yunxi Shen, Daniel Amir, Tegan Wilson, Robert Kleinberg, Vishal Shrivastav, Hakim Weatherspoon
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
