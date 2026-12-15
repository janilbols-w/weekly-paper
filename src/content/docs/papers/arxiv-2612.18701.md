---
title: "OpenAssembler: Customized Machine Learning Compilation and Whole-Model Execution"
description: "Modern GPU deep-learning compilers such as TorchInductor and Triton emit PTX intermediate code and delegate final register allocation, instruction scheduling, and machine-code generation to NVIDIA's closed-source \\texttt{ptxas} assembler."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](https://arxiv.org/abs/2612.18701) · [PDF](https://arxiv.org/pdf/2612.18701)

## 一句话摘要

Modern GPU deep-learning compilers such as TorchInductor and Triton emit PTX intermediate code and delegate final register allocation, instruction scheduling, and machine-code generation to NVIDIA's closed-source \texttt{ptxas} assembler.

## 为什么值得关注

待编辑增强。

## 摘要原文

Modern GPU deep-learning compilers such as TorchInductor and Triton emit PTX intermediate code and delegate final register allocation, instruction scheduling, and machine-code generation to NVIDIA's closed-source \texttt{ptxas} assembler. \textbf{OpenAssembler} is an open-source native compiler (currently support SM80 (NVIDIA A100)) and runtime that eliminates \texttt{ptxas}, Triton, TorchInductor, and cuBLAS fallbacks from GPU code execution: every instruction executed on the GPU is generated, scheduled, and encoded as 128-bit SM80 SASS by OpenAssembler, spliced into a donor ELF cubin container, and verified by an ownership audit. In brief, OpenAssembler is designed to compile and run your customized ML repository with at least $20\%$ speed-up comparing to Triton and Inductor. To construct a sound SM80 backend without vendor ISA documentation, we perform systematic black-box recovery across 13,800 observed instruction records (627 templates) and 136 bit-flip fuzzing seeds (17,408 binary mutations). Controlled A100 microbenchmarks measure scalar fixed-pipe latencies (4, 5, and 13 cycles across 42 instruction pairs), clocked \texttt{HMMA} throughput, six hardware-only concurrency and numeric hazards invisible to functional emulators, and a bit-exact 1,024/1,024-lane tensor-core nominal-exponent accumulation model. On top of this substrate, OpenAssembler applies Z3-proved 32-bit constant integer division, pressure-aware aligned register allocation and spilling, shape-general FP32 model kernels, a stage-pair FP16/BF16 tensor GEMM pipeline with 42 audited (34 nonbaseline, 8 retained) exact shape policies yielding $1.033\text{--}2.460\times$ speedups over its own reference, and per-phase/whole-step CUDA-graph replay (cutting \texttt{causal decoder small} forward host enqueue from $429\,\mu\text{s}$ to $52\,\mu\text{s}$). ... see full abstract in paper

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 3 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: code generation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Qingyang Lucas Fang
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
