---
title: "DSpine2: Scaling Speculative Decoding with Hybrid Linear-Sparse Context and Layer-Wise Propagation"
description: "Modern hybrid foundation models combine sparse or windowed attention caches with fixed-size recurrent linear states, creating two bottlenecks for parallel block speculative decoding."
---

**评分：46/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.42290) · [PDF](https://arxiv.org/pdf/2612.42290)

## 一句话摘要

Modern hybrid foundation models combine sparse or windowed attention caches with fixed-size recurrent linear states, creating two bottlenecks for parallel block speculative decoding.

## 为什么值得关注

待编辑增强。

## 摘要原文

Modern hybrid foundation models combine sparse or windowed attention caches with fixed-size recurrent linear states, creating two bottlenecks for parallel block speculative decoding. On the memory side, dedicated sliding-window attention (SWA) draft caches add serving overhead, complicate prefill-decode (PD) disaggregation, and degrade sharply on distant context-retrievable tokens, whereas drafters that share only target attention caches miss the query-resolved representations written into target linear states as the target processes the prompt. On the coordination side, parallel draft slots either lack intra-trunk interaction or pass post-FFN low-rank codes that blur token identity. We present DSpine2, a parallel block drafter built around Dual-Path Memory, which pairs shared target attention caches for direct prefix lookup with parallel continuation of target linear states carrying query-resolved context, and Token Spine, which passes sparse token expectations in native embedding space before the upper feed-forward layers ahead of Fused Readout. Across Qwen4-35B-A3B, Qwen3.5-9B, and GLM-5.3-Flash, DSpine2 outperforms SWA and shared-KV baselines across every evaluated domain and delivers up to $3.65\times$ end-to-end decoding speedup in SGLang. Scaling training to a 261B-token 128K corpus further lifts Qwen4-35B-A3B acceptance from 4.25 to 4.74 Mean Accepted Length (+11.6%) and leads our unified SpecDiag evaluation and token-level diagnostic framework, while transferring cleanly to DeepSeek-V4.1-Flash.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Haohui Zhang, Keyu Chen, Bo Ke, Yuchen Shi, Jianfeng He, Dahu Feng, Wei Wen, Di Yin, Bo Jiang, Ruizhi Qiao, Zhifeng Shen, Wensheng Lu, Taian Guo, Longhui Zhang, Qiang Liu, Jiahao Wang, Shuhao Chen, Zhenglei Zhou, Xinpeng Zhang, Junru Lu, Lingfeng Qiao, Zihan Xu, Mengdan Zhang, Peixian Chen, Sihan Liu, Pengcheng Yang, Xiaoqian Ma, Ke Li, Weibo Gu, Fan Ye
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
