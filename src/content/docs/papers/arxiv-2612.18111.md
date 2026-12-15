---
title: "Gordian: Cutting the Knot to Upcycle Transformers into Position-Free Long-Context Hybrids"
description: "Hybrid language models interleave linear-attention or state-space layers with a few softmax-attention layers."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.18111) · [PDF](https://arxiv.org/pdf/2612.18111)

## 一句话摘要

Hybrid language models interleave linear-attention or state-space layers with a few softmax-attention layers.

## 为什么值得关注

待编辑增强。

## 摘要原文

Hybrid language models interleave linear-attention or state-space layers with a few softmax-attention layers. Because the recurrent layers encode token order, hybrids pretrained from scratch can drop positional encodings, but the cheap route to a hybrid, upcycling a pretrained transformer, inherits the teacher's rotary embeddings (RoPE) and their limit at the trained length. Gordian removes RoPE during upcycling, with no pretraining, once two things are right. Timing: removed late in distillation, RoPE costs 7.3 points that the model never recovers; removed on random steps early, it costs little. Memory: past the trained window the hybrid fails not in attention but in the linear layers that now carry position, which keep more history than they saw in training; a training-free memory floor and attention temperature correct this, and CARVE places the attention layers. On eight hybrids from four base models, our NoLo models stay within 3 points of their RoPE twins inside the trained window in 22 of 24 cells and match or beat them at 256k, four times the trained length, while decoding 3x faster than the dense base with 3% of its KV cache. On natively pretrained Qwen3.5, NoPE leads its RoPE twin at 2B and is level at 4B except at 128k; pretrained from scratch, it also beats RoPE. (Code and models will be released soon.)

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

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Vansh Bhatia, Mehdi Rezagholizadeh, Aref Jafari, Vikram Appia, Zhenyu Gu, Emad Barsoum
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
