---
title: "DeltaServe: Host-Agnostic Co-Serving of Inference and Fine-Tuning for LLMs"
description: "LLM serving systems are provisioned for peak load to meet strict latency targets, leaving substantial GPU compute idle whenever traffic falls below peak."
---

**评分：45/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2607.28848) · [PDF](https://arxiv.org/pdf/2607.28848)

## 一句话摘要

LLM serving systems are provisioned for peak load to meet strict latency targets, leaving substantial GPU compute idle whenever traffic falls below peak.

## 为什么值得关注

待编辑增强。

## 摘要原文

LLM serving systems are provisioned for peak load to meet strict latency targets, leaving substantial GPU compute idle whenever traffic falls below peak. We present DeltaServe, a host-agnostic co-serving design that converts this idle inference capacity into LoRA fine-tuning throughput while preserving inference service-level objectives (SLOs). DeltaServe requires only multi-LoRA batching support from the inference engine and runs on unmodified vLLM as a plugin. It exploits the shared execution structure of inference prefill and LoRA fine-tuning forward passes to execute fine-tuning samples on the engine's own forward path, using inference-only, fine-tuning-only, or mixed batches. Fine-tuning proceeds through decoupled forward and backward micro-batches. An SLO-aware scheduler, guided by an analytical latency model, admits fine-tuning only when sufficient inference headroom is available and adapts the backward micro-batch size to inference load. We also integrate DeltaServe with SGLang and S-LoRA. Across synthetic and production traces with Qwen3-14B and Qwen3-32B, DeltaServe on vLLM is the only evaluated system that maintains 100% inference SLO compliance, compared with 65.2-98.7% for LLMStation. It simultaneously delivers up to 1.6 times the fine-tuning throughput of LLMStation and 1.9 times that of a vLLM+torchtune baseline, without additional hardware.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: inference engine, llm serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jiaxuan Chen, Jianshu She, Ye Yuan, Rajat Ghosh, Karan Gupta, Qirong Ho, Xue Liu, Oana Balmau
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
