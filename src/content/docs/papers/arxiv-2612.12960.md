---
title: "Architecture-aware Kimi Delta Attention Inference on AMX CPUs"
description: "Contemporary CPUs equipped with Intel Advanced Matrix Extensions (AMX) bring substantial matrix compute to LLM inference, while Kimi Delta Attention (KDA), a delta-rule linear-attention mechanism, is rapidly gaining adoption in production models."
---

**评分：40/100** · LLM 高效推理 > Runtime 与内存效率 > Kernel 与算子融合

[论文原文](https://arxiv.org/abs/2612.12960) · [PDF](https://arxiv.org/pdf/2612.12960)

## 一句话摘要

Contemporary CPUs equipped with Intel Advanced Matrix Extensions (AMX) bring substantial matrix compute to LLM inference, while Kimi Delta Attention (KDA), a delta-rule linear-attention mechanism, is rapidly gaining adoption in production models.

## 为什么值得关注

待编辑增强。

## 摘要原文

Contemporary CPUs equipped with Intel Advanced Matrix Extensions (AMX) bring substantial matrix compute to LLM inference, while Kimi Delta Attention (KDA), a delta-rule linear-attention mechanism, is rapidly gaining adoption in production models. Yet existing KDA inference kernels target GPUs exclusively, and directly porting GPU kernel designs onto AMX CPUs suffers severe latency overhead across both prefill and decode. Through analytical modeling and profiling, we identify three GPU-to-CPU architectural inversions behind this gap: a prefill compute tax from explicit matrix inversion, a prefill memory tax from off-chip inter-chunk staging, and a decode barrier tax from intra-head slicing. Therefore, we redesign KDA inference kernels for AMX CPUs around whole-head locality in each core's private L2 cache, combining head-owned chunk-serial recurrence and sync-free value-dimension parallelism for prefill with fused sequential whole-head execution for decode. On Kimi Linear 48B-A3B across 64 Xeon AMX cores, our kernels achieve $2.66\text{--}3.21\times$ prefill-kernel and $1.17\text{--}1.59\times$ decode-kernel speedups over GPU-flow CPU baselines.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu kernel
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yukun Zhou, Yiming Qiao, Guangxin He
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
