---
title: "Poppins: Why Move So Many Bytes? Accelerating Serverless LLM Cold Starts with Lossless Compressio"
description: "Serverless LLM serving has become a popular, cost-efficient cloud paradigm in recent years."
---

**评分：44/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.15109) · [PDF](https://arxiv.org/pdf/2612.15109)

## 一句话摘要

Serverless LLM serving has become a popular, cost-efficient cloud paradigm in recent years.

## 为什么值得关注

待编辑增强。

## 摘要原文

Serverless LLM serving has become a popular, cost-efficient cloud paradigm in recent years. However, growing model sizes make cold starts increasingly slow due to a prolonged weight-loading phase capped by physical I/O bandwidths. We observe that LLM weights achieve substantial size reduction under modern lossless compression, while high-throughput GPU decompression turns fewer transferred bytes directly into faster weight loading. Based on this insight, we present Poppins, the first serverless LLM serving system built around lossless compression. To adapt lossless compression to multiple loading tiers, Poppins introduces a page-aligned split-plane checkpoint format and multi-tier loading pipeline that keep checkpoints compressed across storage, host memory, and RDMA paths and reconstruct native weights in HBM, accelerating cold starts by 1.59x on average over serverless baselines (up to 42.7x over vLLM). At the cluster scale, Poppins further co-designs a fast model switcher for rapid model switching with a comprehensive model loading scheduler that selects the optimal target GPUs and loading path for instance deployment. Under production traces, Poppins improves SLO attainment by up to 5.05x and cluster throughput by up to 3.79x over state-of-the-art serverless LLM systems.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Tiancheng Hu, Zijing Xu, Yilong Luo, Jin Qin, Shijiao Yu, Junhao Hu, Yuzheng Wang, Xiangyun Deng, Yang Liu, Zhongzhe Hu, Tao Xie
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
