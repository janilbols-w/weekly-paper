---
title: "ResiSpec-CIM: Co-Designing SRAM Compute-in-Memory and 3D Near-Memory Processing for Speculative Inference of Hybrid Linear-Attention and Fine-Grained MoE LLMs"
description: "Hybrid Gated Delta Network (GDN) and Mixture-of-Experts (MoE) models pose three challenges for speculative decoding on edge accelerators."
---

**评分：50/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.42243) · [PDF](https://arxiv.org/pdf/2612.42243)

## 一句话摘要

Hybrid Gated Delta Network (GDN) and Mixture-of-Experts (MoE) models pose three challenges for speculative decoding on edge accelerators.

## 为什么值得关注

待编辑增强。

## 摘要原文

Hybrid Gated Delta Network (GDN) and Mixture-of-Experts (MoE) models pose three challenges for speculative decoding on edge accelerators. Large block-diffusion draft models exceed on-chip compute-in-memory (CIM) capacity, concurrent expert requests contend for near-memory processing (NMP) banks, and partial acceptance requires committing a prefix of recurrent state updates. We present ResiSpec-CIM, which pins draft entry projections in SRAM-CIM and executes the remaining draft layers in place across 16 hybrid-bonded DRAM-NMP channels. Co-activation-aware expert placement, selective replication and two-way spill reduce peak bank queue depth by 20.6-22.2%. An on-die controller selects verification width in three cycles. A 64-slice, 1,024-lane engine commits accepted GDN updates in groups of up to eight while the next draft runs, reducing mean exposed stall from 27.855 to 0.697 microseconds relative to a synchronous periodic DeltaLog baseline. Our 28 nm model with 18 MiB of draft CIM projects 1,340.17 tokens/s on Qwen3.6-35B-A3B and 1,025.81 tokens/s on Qwen3-30B-A3B, corresponding to 1.27x and 1.84x the throughput of autoregressive decoding on the same hardware. Removing the draft CIM reduces logic die area by 41.9-45.1% at a throughput cost of 0.2-0.8%. Reallocating the saved area to KV SRAM or additional NMP channels yields 1.01-1.37x the throughput of the 18 MiB design. We evaluate the digital RTL through co-simulation, hardware-in-the-loop tests, physical design and FPGA implementation. Code is available at https://github.com/xzktx003/ResiSpec-CIM.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 14 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Zukang Xu, Xing Hu, Jiangyong Yu, Chen Xu, Chuyuan Wei, Jing Huang, Xin Si, Dawei Yang
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/xzktx003/ResiSpec-CIM](https://github.com/xzktx003/ResiSpec-CIM)
- 阅读深度：metadata
