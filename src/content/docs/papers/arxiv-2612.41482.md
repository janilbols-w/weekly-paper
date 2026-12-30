---
title: "ReBound: Readout-Aware Boundary Pruning for Efficient Mamba Prefill"
description: "Mamba language models make autoregressive decoding efficient, but prefill still processes every prompt token through every layer."
---

**评分：51/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.41482) · [PDF](https://arxiv.org/pdf/2612.41482)

## 一句话摘要

Mamba language models make autoregressive decoding efficient, but prefill still processes every prompt token through every layer.

## 为什么值得关注

待编辑增强。

## 摘要原文

Mamba language models make autoregressive decoding efficient, but prefill still processes every prompt token through every layer. We propose ReBound, a training-free readout-aware boundary pruning method that runs the selected Mamba layer at full length and then removes low-impact boundary representations before downstream layers. Its score combines channel-mean $\Delta$, selective-update energy, and proximity to the final autoregressive readout, while a calibration-only KL sweep selects the earliest behaviorally safe pruning layer. At 10% FLOP reduction on Mamba-1 2.8B, ReBound reaches 68.0% average lm-evaluation-harness accuracy, only 0.62 points below baseline, and raises WikiText-103 continuation perplexity by only 0.61%. A complete seven-way score ablation shows that the full $\Delta+E+P$ score is best, and calibration generalizes across architectures, with sharp safe-layer transitions at L44 for Mamba-1 2.8B and L52 for Mamba-2 2.7B. On five LongBench tasks, ReBound preserves long-context quality substantially better than $\Delta$-only DTP on both architectures. Measured hardware performance at a separate, approximately 14.8% prefill-FLOP-reduction operating point gives $1.15\times$ latency speedup and $1.157\times$ throughput improvement; measured benefits depend on the batch size, sequence length, and pruning budget. These results show that Mamba token compression should preserve the final readout rather than rely on local token importance alone.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 13 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Apurba Prasad Padhy, Jinhyeok Park, Han Cho, Fernando Camacho, Saibal Mukhopadhyay
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
