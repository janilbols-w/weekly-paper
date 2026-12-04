---
title: "Fine-Tuning Large Models on Smaller GPUs: Does Streaming the Model One Layer at a Time (Layer-Streamed QLoRA) Match Standard QLoRA?"
description: "Fine-tuning adapts pretrained large language models (LLMs) to specific tasks and domains, but full-parameter fine-tuning requires substantial GPU memory and computational resources."
---

**评分：40/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.03585) · [PDF](https://arxiv.org/pdf/2612.03585)

## 一句话摘要

Fine-tuning adapts pretrained large language models (LLMs) to specific tasks and domains, but full-parameter fine-tuning requires substantial GPU memory and computational resources.

## 为什么值得关注

待编辑增强。

## 摘要原文

Fine-tuning adapts pretrained large language models (LLMs) to specific tasks and domains, but full-parameter fine-tuning requires substantial GPU memory and computational resources. Low-Rank Adaptation (LoRA) addresses this limitation by freezing pretrained weights and learning lightweight low-rank matrices. QLoRA further reduces memory requirements by quantizing the frozen model weights to 4-bit precision while maintaining trainable LoRA adapters. However, fine-tuning large quantized models are still constrained by GPU memory capacity. Layer-Streamed QLoRA addresses this challenge by keeping only a subset of model layers in GPU memory at a time and transferring layers between CPU and GPU as they are needed during the forward and backward passes. This reduces peak GPU memory use, at the cost of additional data-transfer overhead. We compare standard QLoRA and layer-streamed QLoRA on twelve configurations from the Phi-3, Qwen3, and Qwen3.5 families, spanning 0.6B to 32B parameters and fine-tuned on Dolly-15k. Ten configurations used the same GPU for both methods; the two largest standard runs used a second GPU. Across the twelve model configurations, benchmark scores are closely matched but not identical: the largest standard-versus-streamed gaps are 0.0099 on GSM8K and 0.0026 on MMLU, with no consistent direction favoring either method. Initial run final evaluation loss relative differences remain below 0.003, while logits and trained checkpoints are not numerically identical. We observed that streaming lowers peak GPU memory in every configuration, at the cost of 1.05$\times$ to 4.99$\times$ longer training on the same GPU, while retaining similar performance. This illustrates the possibility of training larger LLM models using lower computational resources.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ashwini Mandal, Kashish Bataju, Projan Shakya, Supriya Adhikari, Shreya Shrestha, Kristina Ghimire, Vaghawan Ojha
- 发布：2026-12-02；更新：2026-12-03
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
