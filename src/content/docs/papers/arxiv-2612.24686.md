---
title: "Asymmetric Optical Broadcast Memory: Slow Fiber for Fast Prefill"
description: "An Optical Broadcast Memory (OBM) removes model weights from accelerator HBM by broadcasting them over fiber to activation-stationary accelerators, and it serves LLM decode at the throughput of an HBM baseline or better."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.24686) · [PDF](https://arxiv.org/pdf/2612.24686)

## 一句话摘要

An Optical Broadcast Memory (OBM) removes model weights from accelerator HBM by broadcasting them over fiber to activation-stationary accelerators, and it serves LLM decode at the throughput of an HBM baseline or better.

## 为什么值得关注

待编辑增强。

## 摘要原文

An Optical Broadcast Memory (OBM) removes model weights from accelerator HBM by broadcasting them over fiber to activation-stationary accelerators, and it serves LLM decode at the throughput of an HBM baseline or better. Prefill is the harder half. A prompt brings thousands of tokens, but a pass can apply a streamed weight to only as many tokens as the accelerator keeps up with at the fiber rate: 262 at 3.2 TB/s. Long prompts must be chunked over many passes or spread over many accelerators with context parallelism (CP). We show that prefill on OBM wants a slower fiber. At the compute knee, prefill throughput does not depend on the fiber rate, so lighting k times fewer wavelengths per prefill accelerator raises the tokens per pass k-fold for free. We call an OBM whose prefill lines run slower than its decode line asymmetric. The larger batch hides CP's key-value exchange behind attention, gives the routed experts of mixture-of-experts models enough tokens to use much more of their compute, and frees wavelengths for independent lockstep sublines. Its price is on-chip capacity: the stationary activations grow with k, from 8 MB at full rate to 130 MB at k = 16. On 80,000 accelerators serving Llama-3.1-405B, Llama-4-Maverick and DeepSeek-V4-Pro on ShareChat, asymmetric OBM with CP delivers 0.94 times, 0.71 times and 0.88 times the prefill throughput of an HBM baseline at 1.01 times, 1.08 times and 0.99 times its energy per token, prefills a 32k-token prompt in 0.06-0.34 seconds, and removes 4.00-8.44 PB of HBM. Chunking alone loses 2-9% more throughput to attention slack and takes 2.3-3.8 seconds for the same prompt. With prefix caching, chat prefill shrinks to one new token per ten output tokens; running it inside the decode line then cuts the median TTFT by up to 11 times and avoids moving cached KV, but it does not raise throughput and needs a fallback pool sized for peaks.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: prefix caching
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Hannah Atmer, Stefanos Kaxiras
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
