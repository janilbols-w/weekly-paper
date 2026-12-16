---
title: "Computation-In-Transit with Programmable Integrated Photonics"
description: "Computing systems implement communication and computation on separate hardware."
---

**评分：38/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.20444) · [PDF](https://arxiv.org/pdf/2612.20444)

## 一句话摘要

Computing systems implement communication and computation on separate hardware.

## 为什么值得关注

待编辑增强。

## 摘要原文

Computing systems implement communication and computation on separate hardware. As a result, computing on data in transit requires converting optical signals to electrical form and back. These conversions cost 20-30 pJ per bit at every network switch, far more than the arithmetic itself. Here, we show that a programmable silicon photonic mesh can perform arithmetic while routing light, at negligible additional electrical energy. We leverage the balanced Mach-Zehnder interferometer, which outputs the mean intensity of two incoherent inputs, to perform computation-in-transit, averaging $N$ independent optical inputs in $\log_2 N$ stages. On a commercial photonic mesh, we demonstrate four-input averaging with no symbol errors. Applying computation-in-transit to gradient averaging during distributed training of a large language model shows that our fixed-point quantization achieves training loss within 0.65% of a digital baseline. An analytical model quantifies the scaling limits of computation-in-transit. These results establish programmable photonics as a substrate for in-network computation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distributed training
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Arjun Devraj, Bill Owens, Michal Lipson, Rachee Singh
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
