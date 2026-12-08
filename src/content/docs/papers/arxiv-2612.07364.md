---
title: "Autoregressive-to-Block-Diffusion Transfer Needs Its Anchor"
description: "Block-diffusion (BD) language models have recently emerged as a promising paradigm for parallel language generation without a fixed token-by-token order."
---

**评分：43/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.07364) · [PDF](https://arxiv.org/pdf/2612.07364)

## 一句话摘要

Block-diffusion (BD) language models have recently emerged as a promising paradigm for parallel language generation without a fixed token-by-token order.

## 为什么值得关注

待编辑增强。

## 摘要原文

Block-diffusion (BD) language models have recently emerged as a promising paradigm for parallel language generation without a fixed token-by-token order. In this paper, we identify and characterize a structural failure mode in transferring pretrained autoregressive (AR) checkpoints to BD models. This failure arises when standard BD lets the first token attend to the rest of its block instead of only to itself: later tokens can still attend to the first token, but their attention no longer concentrates there. We propose a simple yet effective solution, ReAnchor, that makes one token in the first denoising block attend only to itself while leaving all other rows of the BD attention mask unchanged, thereby supplying a singleton-anchor slot. We show that ReAnchor restores much of the attention to the first token before adaptation, maintains the recovered pattern through continued training, and scores higher than standard BD on all six evaluated downstream benchmarks. More broadly, these results motivate structural-role compatibility in checkpoint transfer: the target attention mask should preserve or recreate the conditions that allow attention roles learned by the source model to continue functioning. Code is available at https://github.com/Fenghaibo-git/ReAnchor.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Haibo Feng, Ruiqi Liang, Dongyang Jin, Huanyu Wang, Jianguo Li, Hanyang Peng, Shiqi Yu
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/Fenghaibo-git/ReAnchor](https://github.com/Fenghaibo-git/ReAnchor)
- 阅读深度：metadata
