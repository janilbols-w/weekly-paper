---
title: "A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement"
description: "Large language model (LLM) agents execute tasks autonomously through natural language reasoning, multi-agent collaboration, and tool integration."
---

**评分：44/100** · AI 基础设施 > 服务平台 > 可观测性与 Benchmark

[论文原文](http://arxiv.org/abs/2612.05702v1) · [PDF](https://arxiv.org/pdf/2612.05702v1)

## 一句话摘要

Large language model (LLM) agents execute tasks autonomously through natural language reasoning, multi-agent collaboration, and tool integration.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model (LLM) agents execute tasks autonomously through natural language reasoning, multi-agent collaboration, and tool integration. Their nondeterministic decisions and complex interactions can obscure the causes of failures in long execution trajectories, complicating diagnosis and repair. This survey reviews trajectory analysis for failure attribution and system enhancement in LLM agents. We examine 55 papers published between early 2025 and April 2026 across software engineering, artificial intelligence, and human-computer interaction. We organize the literature around five dimensions: failure taxonomy, failure attribution, system enhancement and optimization, trajectory monitoring and analysis tools, and datasets and benchmarks. The field has progressed from simple LLM prompting to causal inference, fine-tuned tracer models, and dynamic intervention, but step-level attribution accuracy remains limited and benchmarks still lack diversity. We identify four complementary taxonomic perspectives, four methodological paradigms for attribution, and three families of enhancement strategies. Our assessment of existing benchmarks highlights a shift toward full observability and annotation of unrecoverable failures. We outline how fault localization, program repair, and empirical methods from software engineering can help diagnose failures and improve LLM agents. We maintain a regularly updated collection of papers on LLM agent trajectory analysis at https://github.com/IcyFeather233/Awesome-LLM-Agent-Trajectory-Analysis.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 6 |

## 证据与限制

- taxonomy keywords: observability
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Junjie Wang, Yawen Wang, Mengzhuo Chen, Xiaofei Xie, Chunyang Chen, Fangwen Mu, Zhe Liu, Qing Wang
- 发布：2026-12-03；更新：2026-12-03
- 来源：arXiv；Venue：IEEE Transactions on Software Engineering, vol. 52, no. 11, pp. 3406-3426, 2026
- 代码：[https://github.com/IcyFeather233/Awesome-LLM-Agent-Trajectory-Analysis](https://github.com/IcyFeather233/Awesome-LLM-Agent-Trajectory-Analysis)
- 阅读深度：metadata
