---
title: "TSUMIKI: Local Open-Weight LLMs for Analog IC Layout Behind the Foundry Firewall"
description: "Foundry PDKs are confidential, so LLM-driven analog layout must run on local open-weight models; yet a 27B open model scripting raw mask polygons passes 0 of 20 SKY130 circuits."
---

**评分：39/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.03056) · [PDF](https://arxiv.org/pdf/2612.03056)

## 一句话摘要

Foundry PDKs are confidential, so LLM-driven analog layout must run on local open-weight models; yet a 27B open model scripting raw mask polygons passes 0 of 20 SKY130 circuits.

## 为什么值得关注

待编辑增强。

## 摘要原文

Foundry PDKs are confidential, so LLM-driven analog layout must run on local open-weight models; yet a 27B open model scripting raw mask polygons passes 0 of 20 SKY130 circuits. In TSUMIKI, the LLM never draws polygons: it writes a short Python program of layout intent, a deterministic compiler and router emit the GDS, and an independent verifier grades only that GDS (DRC, LVS, analog constraints, post-layout simulation). Fine-tuned on 3,428 verified SKY130 layouts and repairs, a 27B model on two consumer GPUs solves 155 of 164 held-out leaf blocks within four verifier-guided runs (66-76% in one run), statistically indistinguishable from two frontier closed models (157, 154) and far ahead of non-LLM placers (54-55). On 58-110-device subsystems, where flat synthesis fails for every model (at most 4 of 16), composing verified subcircuits recovers 12 of 16 locally (closed models: 15 and 10) and 6 of 6 on unseen holdouts. Behind the foundry firewall, swapping only the compiler backend transfers a SKY130-trained checkpoint with zero retraining to confidential commercial 65-nm planar CMOS (18/32 [56%] Calibre DRC+LVS+density pass; 28/32 LVS) and 16-nm FinFET (11/32 [34%] pass with 0.35x compiler pitch rescaling), demonstrating end-to-end analog layout generation across commercial nodes entirely on-premise. Code, the 195-task SKY130 evaluation benchmark, and open-weight 9B/27B LoRA models are publicly available at https://keio-csg.github.io/tsumiki/.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Kentaro Yoshioka
- 发布：2026-12-02；更新：2026-12-03
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
