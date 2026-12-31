---
title: "VigenFlow: A Full-Stack DiT Framework for Ryzen AI NPUs"
description: "We present VigenFlow, a full-stack dataflow framework that accelerates diffusion transformer (DiT) models for image generation and editing on AMD Ryzen AI NPUs."
---

**评分：43/100** · AI 基础设施 > 训练与数据中心基础设施 > 能耗、成本与散热

[论文原文](https://arxiv.org/abs/2612.45582) · [PDF](https://arxiv.org/pdf/2612.45582)

## 一句话摘要

We present VigenFlow, a full-stack dataflow framework that accelerates diffusion transformer (DiT) models for image generation and editing on AMD Ryzen AI NPUs.

## 为什么值得关注

待编辑增强。

## 摘要原文

We present VigenFlow, a full-stack dataflow framework that accelerates diffusion transformer (DiT) models for image generation and editing on AMD Ryzen AI NPUs. The framework combines four complementary techniques. ChunkAttn multicasts keys and values across compute tiles while keeping the online softmax state local to each tile. The bandwidth-efficient GEMM kernel (ATB-PR) keeps selected weight tiles on chip for reuse across token blocks. FlowCNN accelerates the variational autoencoder by forming convolution inputs on chip and fusing elementwise operations with convolution. Through dataflow-runtime co-design, we adapt data transfers and attention masks to the output and reference image sizes without recompiling compatible kernels. For four-step 1024 x 1024 generation with 256-token prompts, VigenFlow achieves end-to-end (E2E) speedups of 1.47x on FLUX.2-klein-4B (6.84 s) and 1.25x on FLUX.1-schnell (18.2 s) over the AMD Ryzen AI Software 1.8 NPU baseline. VigenFlow also runs FLUX.2-klein-4B with 512-token prompts (7.44 s) and Z-Image-Turbo (17.04 s), both unavailable in the tested demo. Across the three models, VigenFlow achieves 3.93-5.39x E2E speedups over the integrated GPU and, at the best power efficiency setting, achieves 3.12-4.17x the energy efficiency of the integrated GPU. For FLUX.2-klein-4B editing with 1024 x 1024 input and output images, we measured an E2E latency of 17.71 s.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: energy efficiency
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yazhe Zhang (Clemson University), Shouyu Du (Clemson University), Zhenyu Xu (Clemson University), Miaoxiang Yu (Clemson University), Dingjiang Yan (Clemson University), Zhiheng Ni (Clemson University), Qing Yang (University of Rhode Island), Tao Wei (Clemson University)
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
