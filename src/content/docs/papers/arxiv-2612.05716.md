---
title: "SiblingAttention: Efficient Prefill-Decode Attention Parallelism via Tensor-Vector Specialization"
description: "SiblingAttention 在持久化 CTA 内将 prefill 与 decode warpgroups 分别映射到 Tensor Core 和 CUDA Core，并通过非对称片上资源分配与自适应工作块调度，让两类注意力在同一 SM 中并行执行。"
---

**评分：53/100** · LLM 高效推理 > Serving 与分布式推理 > Prefill-Decode 解耦

[论文原文](http://arxiv.org/abs/2612.05716v1) · [PDF](https://arxiv.org/pdf/2612.05716v1)

## 一句话摘要

SiblingAttention 在持久化 CTA 内将 prefill 与 decode warpgroups 分别映射到 Tensor Core 和 CUDA Core，并通过非对称片上资源分配与自适应工作块调度，让两类注意力在同一 SM 中并行执行。

## 为什么值得关注

该内核针对混合批处理中的执行单元争用，让 prefill 的矩阵计算与 decode 的向量计算互补占用 GPU；其 vLLM 集成结果表明，内核级协同可转化为端到端吞吐和尾部 TTFT 改善。

## 摘要原文

To improve GPU utilization, modern large language model (LLM) serving systems leverage hybrid batching and chunked prefill techniques to process prefill and decode requests together. While such batching naturally enables joint processing of prefill and decode tokens in the model's token-wise layers, attention requires dedicated techniques to exploit prefill-decode parallelism. POD-Attention enables concurrent prefill-decode attention execution within the same GPU streaming multiprocessor (SM), but contention between prefill and decode attention for tensor units (Tensor Cores) causes serialization while leaving vector units (CUDA Cores) underutilized. In this paper, we propose SiblingAttention, an attention kernel that enables effective intra-SM prefill-decode parallelism via tensor-vector specialization. SiblingAttention specializes warpgroups within each persistent CTA to execute either prefill or decode attention, mapping their major computations to the tensor and vector units, respectively, thus mitigating compute unit contention. Building on this, we introduce on-chip storage optimizations that reduce the memory footprints of individual warpgroups and asymmetrically allocate the register and shared memory resources, ensuring prefill-decode attention co-residency under hardware constraints. Furthermore, we develop adaptive work-tile scheduling that allows prefill warpgroups to switch roles and atomically acquire remaining decode work tiles, alleviating workload imbalance under decode-heavy scenarios. Evaluations on Hopper GPUs show that SiblingAttention achieves up to 2.07x mean speedup in prefill-decode attention over POD-Attention across diverse hybrid batch configurations, with near-optimal parallelism efficiency. When integrated into vLLM, SiblingAttention further improves end-to-end serving throughput by up to 15.4% and reduces P95 TTFT by up to 27.7% over POD-Attention.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 16 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: prefill-decode
- quantitative claim detected
- no code link detected in metadata
- 限制：评测限定于 Hopper GPU，主要对比 POD-Attention，且元数据未提供代码；在其他架构、序列长度和请求比例下的收益与调度开销仍需验证。

## 元数据

- 作者：Jianxing Xu, Yuanbo Wen, Yihan Wang, Jun Bi, Jianuo Xin, Xiyue Yu, Zidong Du, Qi Guo
- 发布：2026-12-03；更新：2026-12-03
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：abstract
