---
title: "Bit Flips in Edge AI: Effects of Quantization, Kernels, and Accelerators on Neural Network Fault Behavior"
description: "While we have decades of experience with making conventional computing \"fault-tolerant\", the same is not true of our growing use of AI-based applications where, by their very nature, the results are \"probabilistic\"."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.09186) · [PDF](https://arxiv.org/pdf/2612.09186)

## 一句话摘要

While we have decades of experience with making conventional computing "fault-tolerant", the same is not true of our growing use of AI-based applications where, by their very nature, the results are "probabilistic".

## 为什么值得关注

待编辑增强。

## 摘要原文

While we have decades of experience with making conventional computing "fault-tolerant", the same is not true of our growing use of AI-based applications where, by their very nature, the results are "probabilistic". Thus, this paper asks which deployment choices determine how a neural network fails under hardware faults, especially for embedded and edge uses. We use a methodical process to inject bit flips into the stored parameters of MobileNetV2 and ResNet-18, trained on HiRISE Mars imagery, as deployed on four platforms: an x86 CPU, an Arm CPU (Raspberry Pi 5), an NVIDIA GPU (TensorRT), and a Hailo-8 dataflow NPU. Outcomes show that the type and severity of "errors" are a strong function of where the fault occurred and what kind of object it affected. Number representation, toolchain, and kernel algorithm all shape how faults become errors, while the processor's instruction set does not. For example, TensorRT's Winograd kernels double ResNet18's severe-fault rate in FP32. We also show that how faults are sampled can reverse conclusions, and we explain this with an analytical model whose predictions our experiments confirm and that applies to other systems. Together, these results represent a start in the development of best practices for the design of robust, dependable AI systems.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Reem Shehayib, Xianling Mu, Peter Kogge
- 发布：2026-12-05；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
