---
title: "TensorBridge: Bridging Microscaled FP4 Weights to FP8 Tensor Cores for LLM Serving"
description: "Low-bit LLM serving increasingly targets W4A8 execution, where 4-bit weights reduce memory traffic while 8-bit activations retain a high-throughput Tensor Core path."
---

**评分：51/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.39491) · [PDF](https://arxiv.org/pdf/2612.39491)

## 一句话摘要

Low-bit LLM serving increasingly targets W4A8 execution, where 4-bit weights reduce memory traffic while 8-bit activations retain a high-throughput Tensor Core path.

## 为什么值得关注

待编辑增强。

## 摘要原文

Low-bit LLM serving increasingly targets W4A8 execution, where 4-bit weights reduce memory traffic while 8-bit activations retain a high-throughput Tensor Core path. NVFP4 is an attractive checkpoint format for this regime because its E2M1 payloads and group-16 E4M3 scales preserve accuracy better than coarse integer W4 formats. However, deployed GPUs without native NVFP4 Tensor Core support cannot execute these checkpoints as stored. Keeping these checkpoints on such GPUs falls back to A16 execution and misses the FP8 Tensor Core path. Converting them offline to FP8 or integer W4A8 recovers that path, but either doubles weight traffic or gives up NVFP4's accuracy advantage. This paper presents TensorBridge, a software-defined NVFP4A8 execution path for native NVFP4 checkpoints on Hopper GPUs. TensorBridge treats NVFP4-to-FP8 translation as register-level WGMMA operand construction rather than checkpoint conversion or expanded-weight materialization. Because Hopper's CUDA cores lack FP8 multipliers, it exploits floating-point multiplication approximation (FPMA) to turn E2M1-by-E4M3 scaling into CUDA-core integer shift-and-add operations. These CUDA-core operations construct FP8-compatible operands directly in registers, so Tensor Cores stay dedicated to FP8 WGMMA. TensorBridge reaches 71.98% average zero-shot accuracy, only 0.28 points below BF16 and 0.59 points above W4A8. It outperforms vLLM CUTLASS W4A8 by 1.15$\times$ and NVFP4A16 Marlin by 2.62$\times$ geometric mean. TensorBridge is open-sourced at https://github.com/CLab-HKUST-GZ/atc26-tensorbridge.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 22 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp4, fp8
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Jiaxiang Zou, Yonghao Chen, Rui Meng, Ruilong Wu, Xinyu Chen
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/CLab-HKUST-GZ/atc26-tensorbridge](https://github.com/CLab-HKUST-GZ/atc26-tensorbridge)
- 阅读深度：metadata
