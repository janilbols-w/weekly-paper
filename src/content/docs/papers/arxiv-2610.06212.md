---
title: "Serve Now or Improve Later? Scheduling Self-Evolution in Online Agent Systems"
description: "LLM agents increasingly improve themselves after deployment, distilling experience into tools, guidance, and adapted weights."
---

**评分：40/100** · AI 基础设施 > 服务平台 > 多租户、SLO 与可靠性

[论文原文](https://arxiv.org/abs/2610.06212) · [PDF](https://arxiv.org/pdf/2610.06212)

## 一句话摘要

LLM agents increasingly improve themselves after deployment, distilling experience into tools, guidance, and adapted weights.

## 为什么值得关注

待编辑增强。

## 摘要原文

LLM agents increasingly improve themselves after deployment, distilling experience into tools, guidance, and adapted weights. For a privately deployed model this evolution is local, on the few GPUs that serve. These GPUs are mostly idle, but a lent GPU must serve again before the next burst, pausing evolution does not return capacity until the runtime recovers, and an artifact repays its cost only if published while its demand lasts. We present LearnSched, a scheduler that treats self-evolution as an investment of idle GPU time under a capacity-return constraint. It lends GPUs through revocable leases with warm and cold return paths, plans recalls against forecast demand, ranks candidates by remaining value, and starts work only when waiting would not pay more. On four A100s, ordering candidates by value earns 8.3 times the benefit of arrival order, turning a net loss into a gain. LearnSched earns 22% more net value than a value-aware reactive baseline, with SLO violations within one of serving only, while HPA and a Lyra-style controller push 2.2--3.5% of requests over the SLO. In a calibrated simulator of 8--512 GPUs, LearnSched at 64 GPUs trails an oracle that knows future arrivals by at most 0.5%.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 3 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: slo
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yangbo Wei, Junhong Qian, Zhen Huang, Zhenyu Su, Qifan Wang, Shaoqiang Lu, Rumin Zhang, Chen Wu, Lei He
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
