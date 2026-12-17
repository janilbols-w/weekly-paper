---
title: "MIA: Runtime-Reconfigurable Access to Model Internals in LLM Inference Engines"
description: "As Large Language Models (LLMs) and agents see broader deployment, runtime-time monitoring and intervention become increasingly important."
---

**评分：41/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.22967) · [PDF](https://arxiv.org/pdf/2612.22967)

## 一句话摘要

As Large Language Models (LLMs) and agents see broader deployment, runtime-time monitoring and intervention become increasingly important.

## 为什么值得关注

待编辑增强。

## 摘要原文

As Large Language Models (LLMs) and agents see broader deployment, runtime-time monitoring and intervention become increasingly important. This requires an inference engine to accept diverse requests asking for different layers, tokens, and vectors within one batched step, while meeting the latency targets. However, existing inference engines, which are primarily optimized for high-throughput text generation, are not designed to handle such heterogeneous request efficiently. Recent systems narrow this gap, but each pays for it by trading either throughput, write access, model support, or internal types. Therefore, we present MIA, a plugin for native vLLM server that captures and steers model internals at near-native efficiency. MIA consists of two primary parts, a Scheduler and a Courier. Before each step, the Scheduler decides what each request should read or write based on the batch and turns that decision into a routing entry. The GPU then replays the CUDA graph that reads and writes following those entries with minimal overhead. The Courier moves what the graph produced off the GPU in the background, returning it together with the model's own output. Under open-loop arrivals with requests asking for different layers, MIA generates each output token 2.9--14.1$\times$ faster than existing systems that support per-request hidden state capture during serving from 1 to 16 requests per second. The implementation is published at https://github.com/IBM/vLLM-Hook.git.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: inference engine
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Yunhua Fang, Ching-Yun Ko, Sarathkrishna Swaminathan, Tong Zhang, Pin-Yu Chen
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/IBM/vLLM-Hook.git](https://github.com/IBM/vLLM-Hook.git)
- 阅读深度：metadata
