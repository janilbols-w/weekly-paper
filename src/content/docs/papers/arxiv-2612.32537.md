---
title: "Admission Before Arithmetic: Scaling and Anti-Scaling in LLM Inference"
description: "A smaller model checkpoint leaves more GPU memory for request state, allowing larger batches and higher serving throughput."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.32537) · [PDF](https://arxiv.org/pdf/2612.32537)

## 一句话摘要

A smaller model checkpoint leaves more GPU memory for request state, allowing larger batches and higher serving throughput.

## 为什么值得关注

待编辑增强。

## 摘要原文

A smaller model checkpoint leaves more GPU memory for request state, allowing larger batches and higher serving throughput. This can make an NVFP4 deployment faster even when its kernels are slower at the same batch size. On H100, for example, native FP8 arithmetic can outperform NVFP4 weights widened to BF16, yet the smaller NVFP4 checkpoint can support enough additional work to reverse the deployment ranking. We explain this reversal through four resource effects. Smaller checkpoints admit more requests, require fewer GPUs, and reduce weight traffic; native FP4 arithmetic additionally raises compute throughput where supported. The memory available after loading weights determines how much request state fits. A simple accounting relation predicts measured admission ratios with 0.25% median error and no fitted performance parameter. NVFP4 provides capacity for up to 28.5x as many requests as FP8; compared with BF16, it enables deployments using up to 4x fewer GPUs and reaching up to 5.1x the throughput per GPU. Lower precision offers smaller checkpoints, lower weight traffic, and, with native support, faster arithmetic. Their performance value depends on the model and workload relative to the hardware: the same model can strain a consumer GPU yet leave ample resources on a datacenter GPU. As those resources become sufficient, smaller checkpoints stop enabling larger batches or fewer GPUs, and reduced traffic and faster arithmetic yield diminishing gains. We call this the anti-scaling boundary. As MoE models grow, routed experts account for most additional parameters, while structures retained at wider precision occupy a declining share. Narrow checkpoints therefore remain relevant at larger model sizes. One packed NVFP4 checkpoint can execute across NVIDIA architectures from Turing through Rubin, using native FP4 arithmetic or software widening.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp4, fp8
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Michael Gschwind, Julien Demouth, Carlo del Mundo, Trenton Starkey, Mike Houston
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
