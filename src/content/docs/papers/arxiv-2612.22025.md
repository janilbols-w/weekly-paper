---
title: "Nanbeige4.3-3B: Effective On-Policy Distillation for Strong Compact Agents"
description: "We present Nanbeige4.3-3B, a compact model built on a Looped Transformer architecture with only 3B non-embedding parameters that delivers strong agentic and reasoning capabilities."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.22025) · [PDF](https://arxiv.org/pdf/2612.22025)

## 一句话摘要

We present Nanbeige4.3-3B, a compact model built on a Looped Transformer architecture with only 3B non-embedding parameters that delivers strong agentic and reasoning capabilities.

## 为什么值得关注

待编辑增强。

## 摘要原文

We present Nanbeige4.3-3B, a compact model built on a Looped Transformer architecture with only 3B non-embedding parameters that delivers strong agentic and reasoning capabilities. Building on Nanbeige4.2-3B, we use Nanbeige4.3-33B as the teacher to strengthen the compact model's ability to handle long-horizon interactions. To bridge the teacher--student capability gap, we introduce On-Policy Distillation (OPD) between supervised fine-tuning (SFT) and reinforcement learning (RL). The objective combines dense token-level supervision on student-generated turns with response-level reward weighting, concentrating distillation on responses where the student has more to learn from the teacher. Our data curation pipeline preserves task diversity while upsampling critical decisions, challenging turns, and student errors, and filtering out turns with unreliable teacher supervision or limited room for improvement. Experiments show that our OPD method delivers substantial standalone gains and supports further improvements through subsequent RL. Across 41 benchmarks spanning coding, tool use, professional office work, deep search, and complex reasoning, Nanbeige4.3-3B outperforms all $\le$4B baselines by a wide margin and takes the overall lead over larger 9B and 15B models. Its agentic performance is robust across diverse harnesses, leading the compared models in all nine tested benchmark--harness combinations. Even in fast, non-thinking mode, it outperforms similarly sized models with thinking enabled on the evaluated agentic tasks. These results demonstrate strong agentic capabilities at a compact parameter scale, supporting both reasoning-intensive and fast interactive workflows.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 13 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Nanbeige Lab, :, Chen Yang, Chengrui Huang, Fufeng Lan, Hanhui Chen, Hao Zhou, Haojia Lin, Jianyong Xia, Jiaying Zhu, Jinlin Niu, Kai Wang, Li Wang, Muxuan Li, Qibin Jin, Qiliang Liang, Ran Le, Tao Gu, Tao Zhang, Tianyu Luo, Weizheng Gu, Yang Song, Yun Xing, Yuntao Wen, Zetian Zhang, Ziyao Xu, Zongchao Chen, Zongqiang Li
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
