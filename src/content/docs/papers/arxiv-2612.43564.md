---
title: "FastLoop: Accelerating Inference of Looped Language Models"
description: "Looped language models reuse a block of layers several times per token, which lets a small model match the accuracy of larger ones with a smaller GPU memory footprint."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.43564) · [PDF](https://arxiv.org/pdf/2612.43564)

## 一句话摘要

Looped language models reuse a block of layers several times per token, which lets a small model match the accuracy of larger ones with a smaller GPU memory footprint.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped language models reuse a block of layers several times per token, which lets a small model match the accuracy of larger ones with a smaller GPU memory footprint. Standard inference, however, runs a token's loops one after another, keeps a separate key-value cache for every loop and processes the prompt at full depth. We present FastLoop, a training-free inference library for looped models, with a CUDA engine and ports to llama.cpp and MLX. FastLoop runs the loops of consecutive tokens in parallel, keeps per-loop caches only for recent tokens and prefills the prompt with a single loop. The parallel decoder is exact: in exact arithmetic, it provably emits the same tokens as sequential decoding, for greedy decoding and top-p sampling alike. The two cache shortcuts are approximations, so we evaluate them on downstream tasks. On Dory1.0-4B, FastLoop decodes more than twice as fast as four-loop decoding at close to one-loop memory, with no significant accuracy loss on reasoning, instruction-following, long-context and agentic benchmarks. With FastLoop, Dory needs about as much memory as Qwen3.5-4B and matches Qwen3.5-9B on AIME 2025 and SWE-bench Verified. The parallel decoder also speeds up Ouro and Huginn. Code: https://github.com/David-Berghaus/fastloop

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：David Berghaus, Rafet Sifa, Volkan Cevher, Arber Zela
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/David-Berghaus/fastloop](https://github.com/David-Berghaus/fastloop)
- 阅读深度：metadata
