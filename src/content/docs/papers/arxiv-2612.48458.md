---
title: "Toward Panel-Scale AI Systems"
description: "Rapid growth in artificial intelligence (AI) models has made training and serving systems critical computing infrastructure."
---

**评分：39/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.48458) · [PDF](https://arxiv.org/pdf/2612.48458)

## 一句话摘要

Rapid growth in artificial intelligence (AI) models has made training and serving systems critical computing infrastructure.

## 为什么值得关注

待编辑增强。

## 摘要原文

Rapid growth in artificial intelligence (AI) models has made training and serving systems critical computing infrastructure. Conventional datacenters meet growing resource demands by scaling outward, incurring an infrastructure tax through bandwidth mismatches and networking hardware. Panel-scale computing offers a different path to building larger computers by scaling inward, integrating heterogeneous components within a large panel. Advances in packaging let independently manufactured chiplets be assembled across larger substrates, while emerging interconnects sustain high-bandwidth communication over longer distances. To illustrate what scaling inward enables, we model a system folding a 256-accelerator multi-rack cluster into a single panel that can accommodate a large language model of 3.2 trillion parameters. Compared with the reference multi-rack system, the panel delivers 1.56x memory capacity and 16.0x bisection bandwidth at 44.2% lower power while providing the same peak computational throughput. We suggest that panel-scale computing is a new architectural paradigm, combining the scale and performance of distributed systems with the integration of a single computer.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jason Miller, Haoxiang Huang, Alex Lozano, Boan Fang, William Taylor, Hakam Atassi, Zhukun Wang, Ziji Chen, Mohan Wang, Smita Vijayakumar, Giovanni Tretola, Peng Qian, Aleksandar Ristic-Smith, Kawsar Ali, Patrick Salter, Martin Booth, Dominic O'Brien, Konstantina Vogiatzaki, Dan Rogers, Amro Awad, Noa Zilberman
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
