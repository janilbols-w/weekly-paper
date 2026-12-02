---
title: "A Vector Metadata-Residency Subsystem for Grouped-Query Attention on FPGA Accelerators"
description: "Long-context inference systems increasingly require hardware support for deciding which token or KVcache metadata should remain resident near the accelerator."
---

**评分：38/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2611.38777) · [PDF](https://arxiv.org/pdf/2611.38777)

## 一句话摘要

Long-context inference systems increasingly require hardware support for deciding which token or KVcache metadata should remain resident near the accelerator.

## 为什么值得关注

待编辑增强。

## 摘要原文

Long-context inference systems increasingly require hardware support for deciding which token or KVcache metadata should remain resident near the accelerator. This paper extends a scalar non-stalling metadata-residency tile into a scalable vector subsystem for per-layer, per-head, and grouped-query-attention (GQA) deployment. The scalar tile performs one metadata decision per cycle using dynamic threshold admission, structural hashing, a dual-bank BRAM table, a small CAM stash, bounded score-conditioned eviction, and non-blocking bypass/drop paths. A new 1024-bit vector wrapper instantiates sixteen independent scalar tiles behind sixteen 64-bit lanes, allowing either eight waves for 128 query heads or one wave for sixteen KV groups under an 8:1 GQA mapping when upstream logic emits per-KV-group metadata. Out-of-context synthesis of the vector1024 subsystem on a Xilinx Kintex UltraScale xcku13p device meets a 200 MHz target with +0.255 ns WNS, using 28698 LUTs, 25955 registers, 48 RAMB36E2 blocks, and zero DSPs. Functional simulation passes for the 1024-bit/16-lane wrapper. Trace-level evaluation on Qwen2.5 and DeepSeek attention metadata shows full maximum-score top-K recall by K = 16 in the evaluated grouped schedule; a separate exhaustive DeepSeek-R1 1.5B archive sweep over 28 layers, 12 heads per layer, and 8192 events per head shows high mean maximum-score recall across all 336 traces. The result is metadata-residency and scheduling evidence, not an end-to-end LLM quality or GPU speedup claim

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Venkata Sai Rajesh Malladi
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
