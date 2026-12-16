---
title: "BASIL: Breaking the Autoregressive Bandwidth Limit with Co-Designed Speculative Inference on Edge FPGAs"
description: "Large language models (LLMs) generate tokens autoregressively, making repeated weight reads from off-chip memory a bottleneck for decoding throughput on edge FPGAs."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.19859) · [PDF](https://arxiv.org/pdf/2612.19859)

## 一句话摘要

Large language models (LLMs) generate tokens autoregressively, making repeated weight reads from off-chip memory a bottleneck for decoding throughput on edge FPGAs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) generate tokens autoregressively, making repeated weight reads from off-chip memory a bottleneck for decoding throughput on edge FPGAs. Speculative decoding can ease this bottleneck through parallel verification of candidate tokens, but autoregressive drafting still requires a separate forward pass for each candidate. We present BASIL (Bandwidth-Aware Speculative Inference for LLMs), which unifies prefill, DFlash-based parallel drafting, and target verification on shared token processing engines. By matching the speculative block size to on-chip token parallelism, BASIL reads each model's weights from DDR once per block. Deployment-aligned draft training further increases average acceptance length. At a peak DDR bandwidth of 19.2GB/s, BASIL achieves end-to-end decoding throughputs of 29.4tokens/s on KV260 and 40.1tokens/s on ZCU102 for Qwen3-4B, reaching up to 4.33x the weight-only autoregressive throughput bound.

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

- taxonomy keywords: speculative decoding
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Shaowei Gu, Qinyan Zhang, Xuerui Qiu, Jiabo Tong, Anjie Hu, Yu Shi, Yuanhe Tian, Mingqiang Huang, Guoqi Li
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
