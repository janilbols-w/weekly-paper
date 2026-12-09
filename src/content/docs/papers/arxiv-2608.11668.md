---
title: "HBF Sucks? A Full-Stack Characterization of High-Bandwidth Flash for KV-Centric LLM Serving"
description: "High-Bandwidth Flash (HBF) stacks NAND flash behind a wide, package-local interface, offering flash-scale capacity with lower latency and higher bandwidth than an SSD."
---

**评分：46/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2608.11668) · [PDF](https://arxiv.org/pdf/2608.11668)

## 一句话摘要

High-Bandwidth Flash (HBF) stacks NAND flash behind a wide, package-local interface, offering flash-scale capacity with lower latency and higher bandwidth than an SSD.

## 为什么值得关注

待编辑增强。

## 摘要原文

High-Bandwidth Flash (HBF) stacks NAND flash behind a wide, package-local interface, offering flash-scale capacity with lower latency and higher bandwidth than an SSD. We characterize replacing the SSD tier of a Mooncake-style KV cache offloading runtime with HBF for LL serving, using the TokenSim simulator, four two-hour Qwen-Bailian production traces, five dense and mixture-of-experts models, and H100 and B200 GPU profiles. Against capacity-matched SSD baselines, the roadmap HBF-1 and HBF-2 organizations increase average end-to-end latency by 2-5.5x and reduce maximum SLO goodput by 1.1-2.7x. A cost-benefit model attributes this result to three necessary conditions, none of which the deployment meets: secondary-tier reads must lie on the critical path (C1), later reads must repay each flash write (C2), and delivered bandwidth must be sustainable (C3). Package-local HBF displaces near-tier capacity and bandwidth, so a 3.75x change in HBF latency moves end-to-end latency by less than 1%. The hierarchy keeps reuse in the near tier and sends HBF a write-heavy stream that is projected to throttle thermally below peak bandwidth and to exhaust the write budget sooner than the SSD pool. Guided by these conditions, we propose three mechanisms (flat object access with write skip, compute-synchronized base-die streaming, and weight-KV wear rotation) and show which conditions system policy can satisfy (C2, via placement and admission) and which remain device-level constraints (C3).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Zhuoran Li, Zhuohang Bian, Xin Huang, Yibo Zhao, Guangyu Sun, Youwei Zhuo
- 发布：2026-08-12；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
