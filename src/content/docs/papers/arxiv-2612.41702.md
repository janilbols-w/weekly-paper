---
title: "Beyond the PCIe Bottleneck: Attaching a KV Cache Memory Pool to the Scale-Up Fabric"
description: "Offloading KV cache to a capacity tier is standard for long-context LLM serving, but the realized gain depends on data-path bandwidth."
---

**评分：44/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.41702) · [PDF](https://arxiv.org/pdf/2612.41702)

## 一句话摘要

Offloading KV cache to a capacity tier is standard for long-context LLM serving, but the realized gain depends on data-path bandwidth.

## 为什么值得关注

待编辑增强。

## 摘要原文

Offloading KV cache to a capacity tier is standard for long-context LLM serving, but the realized gain depends on data-path bandwidth. For prefix reuse, concurrent reloads contend for a shared host path; for sparse decode, an HBM hot buffer reduces retrieval traffic at the cost of part of the capacity freed by offloading. Adding capacity behind the same fixed-bandwidth path does not remove this bandwidth constraint. Scale-up interconnects provide a wider, independent ingress, but no memory device exists on any current fabric. We present Tianqu, a KV cache memory pool attached to the scale-up fabric. Tianqu introduces the Memory Bridge Unit (MBU) to bridge the fabric transport to backend memory, provides unified pool addressing with topology-oblivious access planning, and restructures the data path for both access patterns. We implement Tianqu on M100B (xLink) and integrate it with SGLang, HyperCache, and HyperSparse. The pool path sustains 110 GB/s on model-generated reads ($7.5\times$ the host path), reduces prefix-reuse TTFT by up to 56%, and delivers 53.6% higher decode throughput than HiSparse at 128K on H200, with retrieval occupying only 7.8% of each decode step.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: memory pool, offloading
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yuxiang Wang, Zhongliang Zhou, Yueji Liu, Lixin Niu, Jiao Zhang, Yuan Zhang, Yubo Ruan, Yuan Li, Yu Li, Wei Gong, Mao Miao, Yongzhan He, Hai Du, Peilong Wang, Zhenyu Hou, Jian Ouyang, Dou Shen
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
