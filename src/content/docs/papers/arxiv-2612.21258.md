---
title: "KernelFuser: Automating Kernel Fusion with LLM Agents"
description: "Kernel fusion merges memory-bound operators into neighboring GEMM and attention kernels so that intermediate tensors stay on chip."
---

**评分：38/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.21258) · [PDF](https://arxiv.org/pdf/2612.21258)

## 一句话摘要

Kernel fusion merges memory-bound operators into neighboring GEMM and attention kernels so that intermediate tensors stay on chip.

## 为什么值得关注

待编辑增强。

## 摘要原文

Kernel fusion merges memory-bound operators into neighboring GEMM and attention kernels so that intermediate tensors stay on chip. These fused kernels are still written by hand for each model and GPU. LLM agents can now write GPU kernels, but handing fusion to them raises two risks. A kernel with correct outputs can still change the parameter updates in training, and a correct kernel can lose to the fastest unfused implementation. We present KernelFuser, which plans fusions on the forward and backward graphs of a PyTorch module and lets LLM agents write the fused kernels. Fixed gates admit a kernel only where it preserves every parameter update and beats the fastest unfused implementation. Before any kernel is written, a cost model predicts whether a fusion pays off by comparing the time of the kernels that it removes with the time that it adds to the GEMM or attention kernel on other models. Several generated kernels raise the training throughput of an industrial ranking model on B200 GPUs by more than 10%. On open-weight LLMs, the gates admit the fused attention kernel in 142 of 216 H200 configurations and agent-written decode steps in 57 of 78 valid A800 configurations.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: attention kernel
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Wenbin Wang, Junqing Zhou, Ethan Che, Jason Ansel, Max Leung, Jia Liu, Menglu Yu
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
