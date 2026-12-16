---
title: "The Cost of Pruning Looped Language Models"
description: "Looped language models apply a shared block of layers several times, keeping parameter count small but increasing inference cost."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.20448) · [PDF](https://arxiv.org/pdf/2612.20448)

## 一句话摘要

Looped language models apply a shared block of layers several times, keeping parameter count small but increasing inference cost.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped language models apply a shared block of layers several times, keeping parameter count small but increasing inference cost. Weight sharing allows two pruning options: running fewer loops (loop removal) or skipping layers in only some loops (layer pruning). We compare both without recovery training at equal saved computation (the share of skipped layer runs, each a single pass through one layer). Loop removal costs far less than layer pruning. We study two families trained to loop (Ouro-1.4B/2.6B and Huginn-0125) and Qwen3-4B/8B, both standard and with a loop added without training. We select layers to prune using fixed schedules and three criteria: block influence, perplexity (PPL), and Taylor+. At 25% saved computation, loop removal lowers the mean score over seven benchmarks by 0.1 to 1.4 points, versus 14 to 42 points for layer pruning in almost all cases. The performance loss from layer pruning depends on which loops are pruned and whether the loop settles (each pass changing the state less than the last). In Ouro, whose loop does not settle, this loss accumulates across loops; in Huginn, whose loop settles, it comes mainly from pruning the final loops. The main exception follows this pattern: PPL pruning in Huginn loses almost nothing because it prunes only in early loops; at 50% saved computation, its selections fill whole early loops, effectively reproducing loop removal. Models trained to loop are no more sensitive to layer pruning than standard models: at 25% saved computation, the best criterion loses 17.8 to 19.3 points in both Ouro and standard Qwen3. Finally, we test post-pruning recovery with LoopCD, a contrastive decoding method that lets looped models match full-depth performance with fewer loops. It partly recovers the loss from loop removal in Ouro, but does not reduce the cost of layer pruning in any model.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning, weight sharing
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Aakash Kumar Nain, Ayush Thakur, Anmol Sharma
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
