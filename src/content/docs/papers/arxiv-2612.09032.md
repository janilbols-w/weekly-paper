---
title: "Building Trust in Large Language Model-Generated Congestion Control at Scale with Fidelity-Preserving Evaluation"
description: "Large language models (LLMs) can rapidly generate executable algorithms, while building trust in these executable algorithms requires behavioral evidence of how they perform across operating environments."
---

**评分：44/100** · AI 基础设施 > 集群与资源系统 > 网络、RDMA 与互联

[论文原文](https://arxiv.org/abs/2612.09032) · [PDF](https://arxiv.org/pdf/2612.09032)

## 一句话摘要

Large language models (LLMs) can rapidly generate executable algorithms, while building trust in these executable algorithms requires behavioral evidence of how they perform across operating environments.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) can rapidly generate executable algorithms, while building trust in these executable algorithms requires behavioral evidence of how they perform across operating environments. We study this problem for LLM-generated congestion control algorithms (CCAs). Exhaustively collecting such evidence across generated candidate CCAs and operating environments is expensive, making evaluation a bottleneck in the design loop. We observe a family resemblance among candidates produced in the same generation round, where most candidates exhibit substantial shared behavioral structure across operating environments. Our key insight is that evaluation can reuse evidence for this shared behavior and focus the limited measurement budget on candidate-specific differences. Based on this insight, we build EvalTransfer, which fully evaluates selected source candidates, probes each target in a small subset of environments, and reconstructs the target evidence by combining a source-derived component with predicted target-specific residuals. It also builds a behavioral evidence reuse probe mechanism to detect unsuitable reuses. We built a fully measured dataset with approximately 952,560 evaluations and evaluate EvalTransfer on that. Compared with the best prior methods, EvalTransfer reduces emulation cost by 37--55% to achieve the same ranking fidelity, and by 50--80% to achieve the same profile reconstruction fidelity.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: congestion control
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Mingrui Zhang, Hamid Bagheri, Lisong Xu
- 发布：2026-12-05；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
