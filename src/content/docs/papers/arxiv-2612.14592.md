---
title: "ReDefiNER: Rule-Defined Named Entity Recognition"
description: "In real-world entity extraction, the entity types, the span boundaries and the way overlapping types are resolved differ from one application to another, and they keep changing as the requirements change."
---

**评分：41/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.14592) · [PDF](https://arxiv.org/pdf/2612.14592)

## 一句话摘要

In real-world entity extraction, the entity types, the span boundaries and the way overlapping types are resolved differ from one application to another, and they keep changing as the requirements change.

## 为什么值得关注

待编辑增强。

## 摘要原文

In real-world entity extraction, the entity types, the span boundaries and the way overlapping types are resolved differ from one application to another, and they keep changing as the requirements change. In this work, we present ReDefiNER, a 0.8B-parameter non-generative model which extracts and labels exact character spans as per a plain-English rulebook consisting of entity types with one-line descriptions, numbered rules, precedence rules and exclusions. A Qwen3.5-0.8B backbone encodes the rulebook once, with a marker after the section of each type, and its states are reused for all subsequent texts. Each input text is given twice, so that under causal attention the second copy has seen the complete text; a span head scores all spans of up to 16 tokens in this copy, and a label head matches every span with the marker states. The rulebook can be edited at inference time without changing the weights, though how well a rule is followed depends on the rule. With GoLLIE's guidelines converted into rulebooks, ReDefiNER obtains an unweighted mean F1 of 59.8 over GoLLIE's 13 NER datasets, as against 58.1 reported for GoLLIE 34B. Since the test scores of the seven CrossNER and MIT sets were used while selecting the released checkpoint, we also report the other six sets separately, where ReDefiNER gets 48.0 as against 55.7. With rulebooks revised on development data, the 13-set mean goes up to 67.9 with the same weights. Rules which go against common entity-type associations, for example "only revenue amounts, not every amount", often failed in our experiments. The weights, code and all rulebooks used in this paper are released under Apache-2.0.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Cibe Hariharan Kumaresan, Sethuraman T A
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/jungroo-ai/redefiner](https://github.com/jungroo-ai/redefiner)
- 阅读深度：metadata
