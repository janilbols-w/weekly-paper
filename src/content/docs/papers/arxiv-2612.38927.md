---
title: "Understanding and Preventing KV Capacity Driven Metastability in Agentic LLM Serving"
description: "Efficiently provisioning GPUs for LLM serving requires understanding how much additional load a server can sustain while meeting service-level objectives (SLOs)."
---

**评分：43/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.38927) · [PDF](https://arxiv.org/pdf/2612.38927)

## 一句话摘要

Efficiently provisioning GPUs for LLM serving requires understanding how much additional load a server can sustain while meeting service-level objectives (SLOs).

## 为什么值得关注

待编辑增强。

## 摘要原文

Efficiently provisioning GPUs for LLM serving requires understanding how much additional load a server can sustain while meeting service-level objectives (SLOs). However, serving performance is highly sensitive to even small fluctuations in request load near the capacity limit. In this paper, we investigate this sensitivity. For non-agentic serving, we develop an analytical model of decoding performance and show that active key-value (KV) cache demand grows superlinearly with request load. Consequently, a server can approach its capacity limit even when its GPU memory utilization is low. For agentic serving, we identify a more severe failure mode: metastability. We find that a temporary arrival burst can push the server to its KV storage capacity limit, triggering a performance collapse as prefix KV eviction forces subsequent calls to recompute their KV. The performance collapse can remain long after the burst ends due to a positive feedback loop. To prevent the metastability, we propose RampMeter. RampMeter estimates the expected KV demand for open sessions and controls the admission of new sessions to prevent KV storage capacity from being exhausted. Evaluations using two production agentic traces show that RampMeter prevents metastable collapse, restoring almost 90% of calls within their SLOs.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Euijun Chung, Jae Hyung Ju, Junhyeok Park, Moinuddin Qureshi, Hyesoon Kim
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
