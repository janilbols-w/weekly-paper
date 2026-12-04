---
title: "LoopD: Diffusion Drafting for Looped Language Models"
description: "Looped Transformers achieve strong performance with compact parameter sizes by repeatedly applying a shared stack of Transformer blocks across recurrent depths."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.03418) · [PDF](https://arxiv.org/pdf/2612.03418)

## 一句话摘要

Looped Transformers achieve strong performance with compact parameter sizes by repeatedly applying a shared stack of Transformer blocks across recurrent depths.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped Transformers achieve strong performance with compact parameter sizes by repeatedly applying a shared stack of Transformer blocks across recurrent depths. However, they incur higher decoding latency than standard Transformers of comparable parameter size, because every token must pass through all recurrent depths in sequence and the shared weights are accessed again at each depth. Recent pipelined self-speculative decoding methods reduce this latency by drafting tokens from early recurrent states and advancing tokens at different depths in the same batch, but they do not fully exploit shallow loops to draft multiple tokens in parallel, and still spend sequential steps on drafting that could overlap with verification. We therefore present LoopD, a self-speculative decoding framework in which a single shallow loop of the target model, adapted with lightweight low-rank parameters, serves as a diffusion drafter that proposes a block of future tokens in parallel. To keep drafting off the critical path, we embed it in a token-tree scheduler: each block is drafted in the same forward step that advances earlier tokens at deeper recurrent depths, and early-exit predictions from shallow loops are kept as fallback branches, so drafting costs no sequential step and a rejected draft need not stall the pipeline. Under greedy decoding on Ouro-1.4B across five reasoning and coding benchmarks, LoopD achieves up to 5.76$\times$ decoding speedup over autoregressive decoding with bitwise-identical outputs, outperforming LoopSpec and LoopAhead on every benchmark, and reduces the number of sequential recurrence steps per token by up to 8.7$\times$.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Wanqi Yang, Shiwei Liu
- 发布：2026-12-02；更新：2026-12-03
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
