---
title: "Once Generated, Many Times Served: Characterizing and Exploiting Content Recycling in Deep Research Agent Inference"
description: "Deep research agents are multi-agent systems that search, read, and write long, citation-grounded reports."
---

**评分：40/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.09298) · [PDF](https://arxiv.org/pdf/2612.09298)

## 一句话摘要

Deep research agents are multi-agent systems that search, read, and write long, citation-grounded reports.

## 为什么值得关注

待编辑增强。

## 摘要原文

Deep research agents are multi-agent systems that search, read, and write long, citation-grounded reports. One task becomes hundreds of LLM calls, and the bottleneck is inference, not retrieval: the calls take about 78% of end-to-end wall-clock under live web search, a share that depends on the accelerator. We characterize this workload at the LLM-call layer (800 tasks, 15,296 calls) around one property, content recycling: a span of text is generated once but served many times. It is re-read during prefill, and re-emitted, often verbatim, during decode. Recycling is uneven -- per-call copy rates split into a transcriptive and a transformative mode -- yet it is predictable. Our central finding is that a call's copy rate can be read off the target model's prompt-final hidden state by a linear probe, before the call decodes its first token. We put that read-out to work at both ends of inference. Attention-guided selective recomputation repairs only the reused tokens that are both perturbed and attended to, and copy-rate-routed speculative decoding picks each call's drafter in advance. Together they cut end-to-end latency by 17.0-23.8% over the strongest prior stack in each serving regime, and by 33.7-45.0% over vanilla vLLM (up to 1.82x), with report quality statistically equivalent within a pre-registered margin.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yilin Yang, Weidong Shi, Chengming Zhang
- 发布：2026-12-06；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
