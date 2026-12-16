---
title: "What It Costs to Remember: The Energy of Cached Context in LLM Agents"
description: "An AI coding agent works in steps: each step sends the model the agent's whole history so far and asks for the next action."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.20495) · [PDF](https://arxiv.org/pdf/2612.20495)

## 一句话摘要

An AI coding agent works in steps: each step sends the model the agent's whole history so far and asks for the next action.

## 为什么值得关注

待编辑增强。

## 摘要原文

An AI coding agent works in steps: each step sends the model the agent's whole history so far and asks for the next action. That history is long and mostly unchanged from one step to the next, so serving systems keep it in a cache instead of reading it again. Published estimates of agents' energy use assume that reusing cached history costs 10% of reading it fresh, a ratio taken from API prices. The direct energy measurements that we found stop at histories of 8k tokens, while a typical agent step carries about 126k, so to our knowledge the assumption has not been tested at the lengths agents use. We measured the energy of cached history on 2x NVIDIA H100 GPUs serving the Qwen3-30B-A3B model with vLLM, using calls shaped like real agent steps and cached histories of 16k to 240k tokens. In our setup, reading the cached history cost only 0-3% of reading it fresh. Writing the reply cost more as the history grew, however, because each new token is computed against the whole history. Counting both, each 1,000 tokens of cached history added a nearly constant 6 J to every call. As a share of a fresh read, this cost fell as the history grew, and it matched the 10% assumption only near 128k tokens, close to the history of a typical agent step. Sharing the GPUs among several sessions and storing the cache in 8-bit floating point (FP8) each lowered the cost. We conclude that footprint models should charge cached history per token, mostly to output, rather than as a fixed share of input.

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

- taxonomy keywords: fp8
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Mekhala Hithyshini Sreenivasa
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
