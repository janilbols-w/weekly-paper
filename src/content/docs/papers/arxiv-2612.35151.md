---
title: "Contrastive Self-Distillation from User Feedback"
description: "Large language models deployed in production generate a large volume of real user interactions."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.35151) · [PDF](https://arxiv.org/pdf/2612.35151)

## 一句话摘要

Large language models deployed in production generate a large volume of real user interactions.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models deployed in production generate a large volume of real user interactions. Users rarely provide explicit scores, but often correct errors, clarify requirements, or express dissatisfaction in follow-up messages, making subsequent user messages a cheap yet rich learning signal. Self-distillation methods, such as SDPO, use the next user message as hindsight evidence. After reading it, the model re-scores the preceding response, and the resulting token-level score change is distilled back into the model. Although distilling this score change yields strong empirical gains, we show that the change itself contains a systematic confound: even empty templates or unrelated messages induce sizable, response-dependent score shifts. Directly distilling the full score change therefore writes this component into the update, which is unrelated to the current feedback. Theoretically, we show that this component is message-independent and enters the score additively, so it cancels when scores under the real message are contrasted with those under randomly sampled reference messages, without estimating it. Building on this result, we propose CoSD (Contrastive Self-Distillation), which distills how much more the real message shifts the model's scores than a few reference messages from other interactions, requiring no external reward model, preference annotations, or additional generation. Furthermore, CoSD allows cross-session user history to inform how the current message is interpreted. Since message-independent effects of the shared context cancel in the contrast, all branches can condition on user history without distilling the user-dependent normalization it introduces. Extensive experiments across multiple backbone models, two real-world interaction corpora, and both on- and off-policy training show that CoSD improves over the initial model and outperforms SDPO.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Changyue Wang, Qingyao Ai, Mo Yu, Blaze Chen, Weihang Su, Min Zhang, Yiqun Liu
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
