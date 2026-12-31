---
title: "Flash-dLLM: IO-Aware KV Caching and Parallel Decoding for Fast, Memory-Efficient Diffusion LLMs"
description: "Flash-dLLM 是无需训练的扩散式 LLM 推理框架：以 I/O 感知的融合 KV-cache kernel 减少冗余显存搬运，再让同一 dLLM 同时承担 draft 与 verify，以 KV cache 驱动并行解码。摘要报告其相对 Elastic-Cache 在 GSM8K 和 HumanEval 上分别达到 5.1 倍与 11.0 倍加速。"
---

**评分：53/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2609.26796) · [PDF](https://arxiv.org/pdf/2609.26796)

## 一句话摘要

Flash-dLLM 是无需训练的扩散式 LLM 推理框架：以 I/O 感知的融合 KV-cache kernel 减少冗余显存搬运，再让同一 dLLM 同时承担 draft 与 verify，以 KV cache 驱动并行解码。摘要报告其相对 Elastic-Cache 在 GSM8K 和 HumanEval 上分别达到 5.1 倍与 11.0 倍加速。

## 为什么值得关注

工作把 KV cache 与并行解码放在同一显存 I/O 约束下联合设计，直指 dLLM 从算法加速走向可部署系统时的带宽瓶颈；无需额外草稿模型也可降低服务系统的模型管理复杂度。

## 摘要原文

Diffusion large language models (dLLMs) have emerged as a promising alternative to autoregressive LLMs by enabling non-autoregressive text generation. However, inefficient inference limits their practical deployment. Existing methods typically study key-value (KV) caching and parallel decoding in isolation, overlooking the I/O bottlenecks that arise when cache reuse and parallel token verification are combined. We introduce Flash-dLLM, a training-free framework for fast, memory-efficient dLLM inference. We identify GPU memory I/O as a bottleneck in KV caching and address it with a fused, I/O-aware KV-cache kernel that reduces redundant data movement. Building on this cache, we develop a parallel draft-and-verify strategy that uses the dLLM as both drafter and verifier without an auxiliary model. This unified design maintains competitive accuracy while scaling to longer sequences and larger batches. We evaluate Flash-dLLM on mathematical reasoning and code generation. On LLaDA-1.5 with a 512-token generation limit, Flash-dLLM delivers 5.1x and 11.0x the throughput of Elastic-Cache on GSM8K and HumanEval, respectively. Without hyperparameter retuning, Flash-dLLM is fastest in all eight settings on Dream-v0-Base-7B, achieving a 4.0x-16.7x speedup per sample over Fast-dLLM.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: parallel decoding
- quantitative claim detected
- code/artifact link detected
- 限制：方案针对扩散式 LLM，结论不能直接外推到自回归模型。摘要只给出两个任务上的相对加速，未列明硬件、模型规模、批量与序列长度等完整配置，长序列和大批量扩展性仍需结合正文验证。

## 元数据

- 作者：Quan Nguyen-Tri, Mukul Ranjan, Zhiqiang Shen
- 发布：2026-09-22；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/VILA-Lab/Flash-dLLM](https://github.com/VILA-Lab/Flash-dLLM)
- 阅读深度：abstract
