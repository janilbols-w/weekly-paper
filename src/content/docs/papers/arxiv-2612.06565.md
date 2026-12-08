---
title: "Economic Intent Assurance for Multi-Tenant AI-RAN: A Bounded LLM Interface with Assurance-Gap Orchestration"
description: "Shared AI-RAN infrastructure can monetize residual accelerated compute, but an operator's business intent must be converted into enforceable tenant policies without giving a language model authority over radio protection or numerical control."
---

**评分：40/100** · AI 基础设施 > 服务平台 > 多租户、SLO 与可靠性

[论文原文](https://arxiv.org/abs/2612.06565) · [PDF](https://arxiv.org/pdf/2612.06565)

## 一句话摘要

Shared AI-RAN infrastructure can monetize residual accelerated compute, but an operator's business intent must be converted into enforceable tenant policies without giving a language model authority over radio protection or numerical control.

## 为什么值得关注

待编辑增强。

## 摘要原文

Shared AI-RAN infrastructure can monetize residual accelerated compute, but an operator's business intent must be converted into enforceable tenant policies without giving a language model authority over radio protection or numerical control. We present an economic-intent assurance framework in which a large language model (LLM) extracts a bounded qualitative policy profile, a deterministic operator mapping produces tenant assurance targets, and an assurance-gap scheduler allocates only residual capacity after a hard RAN carve-out. On 80 held-out synthetic intents, free-form and schema-constrained extraction achieve 92.50\% and 91.25\% full-profile accuracy, respectively, versus 23.75\% for a frozen rule parser; schema constraints provide no observed accuracy improvement in this controlled test. Across 280 paired runtime simulations, raising the Bronze target from 0.2 to 0.8 increases Bronze fulfillment by 3.865 percentage points while reducing normalized revenue by 3.481\%. A 70-run no-gap ablation attributes up to 3.927 points of Bronze fulfillment gain and a 3.559\% revenue loss to the assurance factor, while its joint-attainment effect depends on operating condition. A price-dominance bound characterizes when the bounded multiplier cannot reverse the nominal class ordering. All allocations preserve the RAN carve-out by design. The results expose a measurable revenue--assurance tradeoff rather than a service-level objective (SLO) guarantee.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: multi-tenant, slo
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ziru Chen, Faquan Wang, Xing Hao, Lin X. Cai
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
