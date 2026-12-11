---
title: "CodecSight: Leveraging Video Codec Signals for Efficient Streaming VLM Inference"
description: "Streaming video analytics increasingly relies on vision-language models (VLMs) to process queries over overlapping video windows."
---

**评分：46/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2604.06036) · [PDF](https://arxiv.org/pdf/2604.06036)

## 一句话摘要

Streaming video analytics increasingly relies on vision-language models (VLMs) to process queries over overlapping video windows.

## 为什么值得关注

待编辑增强。

## 摘要原文

Streaming video analytics increasingly relies on vision-language models (VLMs) to process queries over overlapping video windows. Processing each window independently repeats visual encoding and large language model (LLM) prefilling for shared frames, limiting concurrent stream capacity. Existing visual pruning and Key-Value (KV) reuse reduce stage-specific costs, but window-dependent pruning can change retained tokens across windows, while shifting positions and attention contexts complicate reusing KV states. We present CodecSight, a codec-guided cross-stage query execution system for streaming video analytics. CodecSight uses source-frame-aligned codec metadata to guide visual encoding and LLM prefilling without model-specific training, offline profiling, or repeated online redundancy analysis. Codec motion guides pre-ViT patch pruning, reducing visual computation and downstream tokens. Consistent patch selection and token-to-KV mappings maintain cross-window correspondence. CodecSight corrects reused keys' positional encodings and jointly processes I-frame-aligned refresh spans and new tokens in one prefill pass, avoiding a separate refresh pass and intermediate KV materialization. Implemented on vLLM and evaluated across three VLMs and four video workloads, CodecSight achieves up to a 5.4x speedup in mean time-to-first-token, can serve up to 5.3x as many concurrent streams, and reduces executed FLOPs by up to 89% relative to baselines, with a maximum observed inference-quality decrease of 4.64 percentage points.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yulin Zou, Wenyan Chen, Yan Chen, Anya Rajan, JooYoung Park, Shivaraman Nitin, Luo Tao, Francisco Romero, Dmitrii Ustiugov
- 发布：2026-09-16；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
