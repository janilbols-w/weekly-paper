---
title: "SnowballCost: A Systematic Measurement of the Impact of Ultra-Long Responses on Large Language Model Inference Services"
description: "Modern Large Language Models (LLMs) support ever-larger context windows and output budgets."
---

**评分：39/100** · AI 基础设施 > 服务平台 > 多租户、SLO 与可靠性

[论文原文](https://arxiv.org/abs/2611.37527) · [PDF](https://arxiv.org/pdf/2611.37527)

## 一句话摘要

Modern Large Language Models (LLMs) support ever-larger context windows and output budgets.

## 为什么值得关注

待编辑增强。

## 摘要原文

Modern Large Language Models (LLMs) support ever-larger context windows and output budgets. Under autoregressive decoding, the cost of generating a response grows faster than its length, yet the cost that ultra-long responses impose on LLM inference services remains underexplored. We present SnowballCost, a framework that measures this cost across serving engines, models, and GPU configurations. From the measurements we derive an inference cost model and calibrate it. Its coefficients are set by the model architecture, the GPU specifications, and the serving engine, so one calibration carries over to other deployments. The cost model also gives two threshold lengths, one at which a linear cost estimate fails and one at which a request stops being profitable. We find that (1) even optimized engines such as vLLM and SGLang exhibit super-linear growth in inference time at extreme response lengths, up to 1M tokens. (2) When served alongside requests with ultra-long responses, normal requests are only slightly affected, and their SLO attainment barely changes. The requests with ultra-long responses themselves take longer to generate each token as their output grows, and a few of them occupy the provider's GPUs long after the normal traffic has finished. (3) An ultra-long response can become unprofitable before it completes. Our framework, request traces, and analysis scripts are available at https://github.com/fengxijia/SnowballCost.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: slo
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Xijia Feng, Han Qiu, Jianshuo Dong, Biplab Sikdar
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/fengxijia/SnowballCost](https://github.com/fengxijia/SnowballCost)
- 阅读深度：metadata
