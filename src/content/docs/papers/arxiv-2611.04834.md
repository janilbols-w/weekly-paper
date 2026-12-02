---
title: "Feeling of Knowing in Large Language Models"
description: "Large language models (LLMs) are frequently updated through post-training techniques to maintain up-to-date knowledge in real-world deployment."
---

**评分：42/100** · AI 基础设施 > 服务平台 > Gateway、路由与弹性

[论文原文](https://arxiv.org/abs/2611.04834) · [PDF](https://arxiv.org/pdf/2611.04834)

## 一句话摘要

Large language models (LLMs) are frequently updated through post-training techniques to maintain up-to-date knowledge in real-world deployment.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) are frequently updated through post-training techniques to maintain up-to-date knowledge in real-world deployment. Their reliability depends not only on what the LLM knows, but also on whether it knows what it knows---which we study as functional feeling of knowing (FoK). FoK serves as the underlying signal for selective generation, retrieval triggering, and model routing. Miscalibrated FoK makes systems overconfident on unknown questions or unnecessarily refuse questions they could have answered. As LLMs are updated through post-training, however, we discover that what an LLM knows can change without a corresponding update to its FoK. This creates a knowledge--FoK desynchronization challenge, where FoK estimators calibrated to the pre-trained LLM become unreliable as the model's knowledge state evolves. To address this challenge, we propose a two-channel design: a knowledge channel that changes what the LLM knows and a FoK channel that judges whether the current knowledge state supports answering. We train these channels with a three-stage procedure: on-policy supervised fine-tuning (OP-SFT) updates the knowledge channel from corrected on-policy answers, knowledge-delta FoK training (K$\Delta$-FT) trains the FoK channel over intermediate knowledge states, and FoK-guided policy optimization (FGPO) uses the judgment to generate the corresponding answer or explanation. Experiments on four datasets show that explicit FoK alignment substantially improves judgment quality on updated knowledge. The code is available at https://github.com/Applied-Machine-Learning-Lab/NeurIPS2026_Know-thyself.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: model routing
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Zichuan Fu, Xian Wu, Jingtong Gao, Wenlin Zhang, Jiaxuan Li, Binhao Wang, Yimin Deng, Guojing Li, Xiaopeng Li, Derong Xu, Yefeng Zheng, Xiangyu Zhao
- 发布：2026-11-04；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/Applied-Machine-Learning-Lab/NeurIPS2026_Know-thyself](https://github.com/Applied-Machine-Learning-Lab/NeurIPS2026_Know-thyself)
- 阅读深度：metadata
