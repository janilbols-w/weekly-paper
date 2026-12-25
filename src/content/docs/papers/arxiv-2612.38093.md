---
title: "Adelia: A 4nm LLM Processing Unit with Streamlined Dataflow and Dual-Mode Parallelism for Maximizing Hardware Efficiency"
description: "The proliferation of large language models as cross-domain foundation models is fueled by aggressive scaling in both parameter counts and inference-time computation."
---

**评分：39/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.38093) · [PDF](https://arxiv.org/pdf/2612.38093)

## 一句话摘要

The proliferation of large language models as cross-domain foundation models is fueled by aggressive scaling in both parameter counts and inference-time computation.

## 为什么值得关注

待编辑增强。

## 摘要原文

The proliferation of large language models as cross-domain foundation models is fueled by aggressive scaling in both parameter counts and inference-time computation. The emergence of sophisticated reasoning models further accelerates this trend, demanding longer context windows and escalating the computational and memory burdens of inference. A fundamental challenge arises from the bimodal nature of large language model (LLM) inference, which consists of a compute-bound prefill phase and a memory-bound decode phase. This duality creates a significant performance bottleneck for conventional architectures like GPUs and NPUs, which are typically optimized for only one phase, leading to severe underutilization of resources in the other. This paper introduces Adelia, a novel LLM inference accelerator designed to resolve this challenge by co-optimizing for both memory and compute efficiency. Adelia features a streamlined dataflow that aligns sustained compute throughput with available external memory bandwidth, maximizing utilization across both inference phases. Its architecture features powerful matrix and vector execution engines fed by a systolic parameter path interconnect, which efficiently multicasts model parameters and key-value caches for spatial reuse, all orchestrated by a RISC control processor that provides dynamic instruction dispatch and enables dual-mode parallelism. By holistically addressing the bimodal bottleneck, Adelia demonstrates high performance and scalable efficiency during inference. Fabricated in Samsung's 4nm process, Adelia achieves a high throughput of 512.6 Tokens/s on Phi-3-mini with an end-to-end runtime of 5.993s, and 65.72 Tokens/s on LLaMA-30B with a runtime of 46.741s.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Sukbin Lim, Jung-Hoon Kim, Seungjae Moon, Junseo Cha, Dongjin Seo, Jongho Kim, Hunjong Lee, Jinwon Lee, Joo-Young Kim
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
