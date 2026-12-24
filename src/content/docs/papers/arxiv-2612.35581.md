---
title: "Fast Kernels Are Not Fast Pipelines: The Kernel Adoption Problem in Small-Batch Inference, and a Verified Structural Composition Layer for On-Device and Physical AI"
description: "Hugging Face Kernels has made optimized kernels easy to package, version and load across hardware-specific implementations."
---

**评分：47/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.35581) · [PDF](https://arxiv.org/pdf/2612.35581)

## 一句话摘要

Hugging Face Kernels has made optimized kernels easy to package, version and load across hardware-specific implementations.

## 为什么值得关注

待编辑增强。

## 摘要原文

Hugging Face Kernels has made optimized kernels easy to package, version and load across hardware-specific implementations. This work builds on that substrate and addresses the half it leaves open: making a kernel available does not determine where it belongs in a model, how it composes with adjacent kernels and state, or whether its local speedup survives end to end. We call this the kernel-adoption problem. It bites hardest where inference is not throughput-bound -- robot control loops, on-device and embodied pipelines, batch fixed by the application rather than by a scheduler -- because there the per-step fixed costs between kernels are a first-order term. We measure it. With the same kernels, weights and calibration, per-operator substitution of an FP8 feed-forward kernel is net negative against the unmodified host at every measured row count, while composing those kernels into one structural region is 1.65-2.07x faster than the per-operator form and 1.10-1.37x faster than torch.compile. Adding a strictly faster FP4 projection kernel to a 48.0 tok/s hybrid 27B pipeline produced 25.4 tok/s, with bit-identical output tokens. We introduce FlashRT Structures, a verified structural composition layer for heterogeneous PyTorch hosts. A structure describes a semantic computation region or execution schedule independently of its host binding and its kernel provider; structures are discovered in unmodified hosts or bound explicitly, and activate only after conformance, fidelity and end-to-end profitability checks. Across eleven checkpoints, seven host ecosystems (transformers, diffusers, lerobot, openpi, Isaac-GR00T, vLLM, SGLang) and two GPU architectures, this delivers 1.5x-3.6x end to end over the strongest baseline we can reproduce per library, a further 1.2x-2.1x inside a serving engine's own captured decode path, and runs three checkpoint/host pairs their own stack cannot.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp4, fp8
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Liang Su
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
