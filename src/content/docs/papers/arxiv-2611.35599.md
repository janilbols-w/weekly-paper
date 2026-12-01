---
title: "AsterMind V1: Exploring Space Intelligence"
description: "Rapidly growing demand for large language model (LLM) inference is increasing the power and infrastructure required to scale serving capacity."
---

**评分：42/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2611.35599) · [PDF](https://arxiv.org/pdf/2611.35599)

## 一句话摘要

Rapidly growing demand for large language model (LLM) inference is increasing the power and infrastructure required to scale serving capacity.

## 为什么值得关注

待编辑增强。

## 摘要原文

Rapidly growing demand for large language model (LLM) inference is increasing the power and infrastructure required to scale serving capacity. Orbital computing offers a new deployment environment in low Earth orbit (LEO), where onboard solar generation can reduce dependence on terrestrial power and datacenter infrastructure. However, provisioning compute and power in orbit does not guarantee usable LLM serving capacity for terrestrial users. Orbital motion continuously changes ground access and inter-satellite communication paths, while request execution changes compute load and reusable session state. Quantifying this gap and identifying the underlying bottlenecks require these coupled dynamics to be modeled jointly. We introduce AsterMind, an extensible constellation-scale simulation framework that jointly models orbital dynamics, computation and communication to evaluate end-to-end orbital LLM serving. AsterMind constructs a time-resolved hierarchical constellation model which is organized into three levels: satellite, formation, and constellation. It also incorporates a state-coupled runtime simulation engine to replay geo-temporal workloads and simulate end-to-end request execution on a shared event timeline. Using AsterMind, users can configure simulation scenarios, integrate custom strategies, and compare alternative designs under consistent workloads and constraints. These capabilities support researchers and engineers in carrying out work including communication system verification, computing payload design and constellation planning. AsterMind is open-sourced at https://github.com/GUANYU-Tech/AsterMind.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Lidong Guo, Yuze Liu, Jinwen Huang, Teng Jia, Qian Wang, Shengen Yan, Shengqing Shi, Yi Shan, Zhenhua Zhu, Yu Wang
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/GUANYU-Tech/AsterMind](https://github.com/GUANYU-Tech/AsterMind)
- 阅读深度：metadata
