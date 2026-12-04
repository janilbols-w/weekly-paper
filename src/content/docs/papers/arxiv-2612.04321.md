---
title: "Unwrite: Deleting Records from Linear Attention Memory without Replay"
description: "Deleting a record read at inference time is important for language model assistants when a user has entered wrong or sensitive information."
---

**评分：40/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.04321) · [PDF](https://arxiv.org/pdf/2612.04321)

## 一句话摘要

Deleting a record read at inference time is important for language model assistants when a user has entered wrong or sensitive information.

## 为什么值得关注

待编辑增强。

## 摘要原文

Deleting a record read at inference time is important for language model assistants when a user has entered wrong or sensitive information. Softmax attention can drop the keys and values of the record, but linear attention mixes every token into fixed-size recurrent states without per-token entries. We identify two limitations of the existing remedies: (i) replay reprocesses everything read after the record, and (ii) cheaper remedies subtract a difference saved when the record is read and miss the record's effect on later tokens. We propose Unwrite, which addresses both limitations by maintaining the record-free state alongside the model as it reads the text. Specifically, Unwrite runs the model on a copy of its state that skips the record and stores the difference between the two states at low rank. This copy reads every later token in the same forward pass as the model and thus captures the record's effect on these tokens. While needing neither the text nor a checkpoint, a single deletion is one addition that equals replay at full rank on purely recurrent models. Empirically, Unwrite matches replay on answers on three linear attention models and removes more of the record's effect than attention masking on a hybrid model. Since its extra work is done during reading, a deletion takes about 1.4 ms and is up to $739\times$ faster than checkpoint replay on Gated DeltaNet 1.3B.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Yihao Qiao, Sihao Hu
- 发布：2026-12-02；更新：2026-12-03
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/yihao-qiao/Unwrite](https://github.com/yihao-qiao/Unwrite)
- 阅读深度：metadata
