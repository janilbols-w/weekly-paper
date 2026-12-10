---
title: "Repurposing Microcontroller Graphics Engines for Deep Learning Inference"
description: "Modern wearable devices and home appliances increasingly incorporate display screens to visualize information."
---

**评分：48/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.10988) · [PDF](https://arxiv.org/pdf/2612.10988)

## 一句话摘要

Modern wearable devices and home appliances increasingly incorporate display screens to visualize information.

## 为什么值得关注

待编辑增强。

## 摘要原文

Modern wearable devices and home appliances increasingly incorporate display screens to visualize information. These displays are driven by a graphics engine on the device's microcontroller (MCU), which primarily render the visual outputs. However, this hardware sits idle whenever the screen is off or static, which accounts for most of the device's runtime. We argue that this hardware can be repurposed to serve as an accelerator for processing tasks such as deep learning (DL) inference. Although desktop and mobile GPUs are widely used for computations, repurposing MCU graphics engines (GEs) for such workloads is, to our knowledge, unexplored. To address this, we characterise five GEs on four commodity MCUs and demonstrate how their drawing operations can support core DL layers, including convolutions, activations, and pooling. Following this characterisation, we develop a compiler that maps DL model operations across the CPU and GEs to optimise for latency, energy, or CPU busy time within a specified accuracy limit. Across eight sensing models spanning audio, vision, and motion, the resulting executions run 1.16x to 1.47x faster, consume 1.17x to 1.30x less energy, and reduce CPU busy time by 1.28x to 1.80x on average, depending on the board, compared with SIMD-optimised CPU-only execution. Furthermore, a camera-and-display prototype confirms that offloading inference to the GE does not contend with the display operations. In a smart-glasses use case, the GE also complements an on-chip NPU by preparing camera frames, increasing the frame rate by 5.2x while leaving the CPU free 96% of the time. The compiler is open source at https://github.com/VIS-WA/gfxc

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 8 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: offloading
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Savitha Viswanadh Kandala, Rajashekar Reddy Chinthalapani, Supun Kuruppu, Aditya Anirudh Jonnalagadda, Ambuj Varshney
- 发布：2026-12-08；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/VIS-WA/gfxc](https://github.com/VIS-WA/gfxc)
- 阅读深度：metadata
