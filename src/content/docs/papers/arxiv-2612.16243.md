---
title: "KVCC: Compiling KV Cache Optimizations into Production Inference Engines"
description: "KV cache optimizations, i.e., methods that modify the shape, data type, or content of the KV cache of LLMs, show large throughput gains and latency reductions in their research prototypes, yet they rarely make their way into production serving engines (e.g., vLLM, SGLang)."
---

**评分：48/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.16243) · [PDF](https://arxiv.org/pdf/2612.16243)

## 一句话摘要

KV cache optimizations, i.e., methods that modify the shape, data type, or content of the KV cache of LLMs, show large throughput gains and latency reductions in their research prototypes, yet they rarely make their way into production serving engines (e.g., vLLM, SGLang).

## 为什么值得关注

待编辑增强。

## 摘要原文

KV cache optimizations, i.e., methods that modify the shape, data type, or content of the KV cache of LLMs, show large throughput gains and latency reductions in their research prototypes, yet they rarely make their way into production serving engines (e.g., vLLM, SGLang). The reason is twofold. First, researchers face a steep learning curve to rewrite the methods with the engine internals. Second, each optimization injects additional logic into the serving engines; accepting careless designs for it causes maintenance overhead and slowdown. To close this gap, our key insight is that, despite their diversity, KV cache optimizations can be composed from one small set of fundamental operations, each of which can be implemented once for each serving engine as a plugin, without changes to its source code. We build KVCC, the first complete system (DSL, compiler, and runtime) that compiles PyTorch-like code written for KV cache optimizations into programs that run in unmodified serving engines. KVCC separates the development complexity of KV cache optimizations from that of the serving engines: engines focus on extreme system performance on each model and hardware, while KV cache optimizations keep exploring optimization algorithms. We implement KVCC on vLLM and SGLang, and evaluate it with 14 methods on a wide range of workloads and model architectures. Compared with the methods' hand-written integrations in these engines, KVCC matches or exceeds their throughput with 22-631x fewer lines of code. KVCC also helps KV cache optimizations with no prior hand-written integration achieve up to 3.3x higher output throughput.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yuyang Huang, Yuhan Liu, Rui Zhang, Junchen Jiang
- 发布：2026-12-10；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
