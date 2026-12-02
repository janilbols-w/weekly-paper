---
title: "AdaptShift: Reducing GPU Energy in LLM Serving under Changing Loads and Variable Clock Transition Delays"
description: "Growing demand for LLM inference increases GPU energy consumption and serving costs."
---

**评分：47/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2611.41045) · [PDF](https://arxiv.org/pdf/2611.41045)

## 一句话摘要

Growing demand for LLM inference increases GPU energy consumption and serving costs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Growing demand for LLM inference increases GPU energy consumption and serving costs. The most energy-efficient GPU frequency varies with the serving load, and a frequency change can take effect after the workload has shifted again. We present Adaptshift, an iteration-level GPU frequency controller that selects energy-efficient operating points under latency service-level objectives (SLOs) and accounts for the time needed to reach them. The Iteration Latency Predictor composes reusable kernel performance models to predict latency across frequencies. The Dual-objective Frequency Selector uses these predictions and GPU power models to choose the lowest-energy frequency within the iteration's latency budget. The Adjustment Decision Maker combines the expected workload duration with a measured distribution of downshift effective times to estimate whether a downshift will take effect early enough to save energy. We implement Adaptshift in SGLang and evaluate it on three GPU types using two production traces, covering dense models, mixture-of-experts models, colocated serving, and prefill--decode disaggregation. Adaptshift saves up to 40.2% GPU energy and achieves up to 1.67$\times$ output tokens per joule (TPJ) relative to NVIDIA's default frequency management. Compared with throttLL'eM and GreenLLM, it achieves up to 1.41$\times$ TPJ while reducing time-to-first-token (TTFT) and time-per-output-token (TPOT) SLO violation rates by up to 2.67$\times$ and 22.5$\times$, respectively.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yunfan Cui, Kaixuan Zhang, Shuhao Zhang, Jiaqi Shi, Shiyou Qian, Luping Wang, Jian Cao, Guangtao Xue, Cheng Huang, Guodong Yang, Liping Zhang
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
