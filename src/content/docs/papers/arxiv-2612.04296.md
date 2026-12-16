---
title: "NIR2FPGA: Compiling Dataflow Accelerators from the Neuromorphic Intermediate Representation"
description: "Neuromorphic computing algorithms and hardware exploit temporal sparsity of neural computation to reduce energy and latency relative to conventional neural networks."
---

**评分：46/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.04296) · [PDF](https://arxiv.org/pdf/2612.04296)

## 一句话摘要

Neuromorphic computing algorithms and hardware exploit temporal sparsity of neural computation to reduce energy and latency relative to conventional neural networks.

## 为什么值得关注

待编辑增强。

## 摘要原文

Neuromorphic computing algorithms and hardware exploit temporal sparsity of neural computation to reduce energy and latency relative to conventional neural networks. The co-design gap between neuromorphic hardware and software platforms remains a significant barrier to progress in the field. The Neuromorphic Intermediate Representation (NIR) addresses this by formalising computations as platform-independent graphs of dynamical systems, representing neuromorphic computations as a composition of ``primitives'' which build up complex models or spiking neural networks (SNNs). NIR has been used as a comparability layer across platforms, but its effectiveness in communicating semantics is untested. In this paper, we test this assumption by constructing a compiler that lowers a NIR graph into a digital circuit, executable by an FPGA. We (1) establish a theoretical framework to carry NIR primitives across various computational environments, (2) implement a toolchain, NIR2FPGA, to compile an input NIR graph into a streaming dataflow accelerator optimised for throughput, and (3) evaluate our claimed advantages using the output accelerator targeting a PYNQ-Z2 FPGA. To evaluate the effectiveness of primitive-level verification, we show the discretisation and quantisation effects of our accelerator, which outlines how an accelerator can be verified bottom up. We demonstrate general applicability by successfully compiling a spiking wavelet encoder for the MIT-BIH dataset and a dense network solving MNIST. The wavelet encoder is able to effectively encode a signal from the MIT-BIH dataset at 2,848 samples per second, and the MNIST network compares favourably in performance and utilisation metrics, processing 2.8x more images than Spiker+. This work demonstrates a novel FPGA dataflow compilation using NIR as the input representation, and lays for future NIR iterations.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: sparsity
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Michail Rontionov, Francisco Ayala Le Brun, Nassim Beladel, David Thomas, Charlotte Frenkel, Jens Egholm Pedersen
- 发布：2026-12-02；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
