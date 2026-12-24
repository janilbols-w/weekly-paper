---
title: "From rules to prompts: a preliminary evaluation of a local large language model pipeline for evidence retrieval in patient-safety incident review"
description: "Evaluating patient-safety incident reports requires clinical reviewers to search electronic health records that often contain hundreds, and occasionally thousands, of free-text notes."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.35723) · [PDF](https://arxiv.org/pdf/2612.35723)

## 一句话摘要

Evaluating patient-safety incident reports requires clinical reviewers to search electronic health records that often contain hundreds, and occasionally thousands, of free-text notes.

## 为什么值得关注

待编辑增强。

## 摘要原文

Evaluating patient-safety incident reports requires clinical reviewers to search electronic health records that often contain hundreds, and occasionally thousands, of free-text notes. While our earlier concept-search system relied on manually engineered vocabularies and deterministic rules that do not scale to open-ended review, this preliminary study evaluates whether a concise behavioral prompt on local open-weight language models can replace such engineering without data leaving the hospital. We developed an on-premises pipeline that converts incident reports into structured queries, retrieves candidate notes from MIMIC intensive care records via hybrid search, applies whole-document relevance filtering using an ensemble of two independently trained models, and extracts supporting evidence strictly as verbatim sentences. Across 21 incident cases (3,411 notes) evaluated against a partially verified, model-generated reference standard via stratified Horvitz-Thompson estimation, the standard configuration achieved 97.2% estimated recall (95% CI 96.7-99.1%; conservative bound 65.7%) and 44.6% precision in 8.4 minutes per case. Evaluating full documents rather than excerpts increased recall from 73.6% to 83.9%, and combining two distinct model families raised it to 97.2%, whereas note-type-specific rules cut recall by ~40 percentage points. Automated case verdicts agreed with clinician consensus in 17 of 21 cases ($\kappa = 0.39$), though the small sample limits definitive conclusions. Local open-weight models can enable high-recall, auditable evidence retrieval for open-ended review on premises, though low precision and latency remain unresolved and automated verdicts must serve as unverified suggestions under human oversight. For recurring, predefined clinical concepts, specialized rule-based and hybrid architectures remain faster, more precise, and deterministic.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: low precision
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Geir Thore Berge, Tor Oddbj{\o}rn Tveit
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
