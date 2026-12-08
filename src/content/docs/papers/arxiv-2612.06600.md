---
title: "Coordination or Conditioning? What Parallel Decoding Loses in Diffusion Language Models"
description: "Diffusion language models are fast because they decode in parallel, filling several positions per model call, and they lose quality for the same reason."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.06600) · [PDF](https://arxiv.org/pdf/2612.06600)

## 一句话摘要

Diffusion language models are fast because they decode in parallel, filling several positions per model call, and they lose quality for the same reason.

## 为什么值得关注

待编辑增强。

## 摘要原文

Diffusion language models are fast because they decode in parallel, filling several positions per model call, and they lose quality for the same reason. The usual explanation, that positions sampled independently cannot coordinate, is only half the story: each position is also sampled from a stale prediction, made before the others were filled. Measuring parallel decoding against its sequential counterpart, the same model filling the same positions one at a time, we prove that their divergence splits exactly into these two parts, a coordination gap and a conditioning gap. As the temperature falls to zero, the coordination gap vanishes, while the conditioning gap vanishes or diverges according to whether the two decoders' greedy choices agree. The same two gaps govern how many extra model calls it takes to remove the loss entirely. In preregistered experiments on CoDA 1.7B and LLaDA 8B, conditioning alone costs greedy parallel decoding 22.5 to 27.5 points of HumanEval accuracy.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: parallel decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jipeng Li, Yanning Shen
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
