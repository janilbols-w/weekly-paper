---
title: "Accelerating RL Post-Training Rollouts via System-Integrated Speculative Decoding"
description: "Reinforcement learning (RL) post-training of frontier language models is increasingly bottlenecked by autoregressive rollout generation, and most rollout accelerators gain throughput by changing the sampling or optimization regime."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2604.26779) · [PDF](https://arxiv.org/pdf/2604.26779)

## 一句话摘要

Reinforcement learning (RL) post-training of frontier language models is increasingly bottlenecked by autoregressive rollout generation, and most rollout accelerators gain throughput by changing the sampling or optimization regime.

## 为什么值得关注

待编辑增强。

## 摘要原文

Reinforcement learning (RL) post-training of frontier language models is increasingly bottlenecked by autoregressive rollout generation, and most rollout accelerators gain throughput by changing the sampling or optimization regime. We describe the design, implementation, and evaluation of speculative decoding as a lossless rollout accelerator in NeMo RL, an open-source RL post-training framework with a vLLM rollout engine and a Megatron learner. The integration works with both synchronous and asynchronous pipelines and supports EAGLE-3 draft heads, standalone draft models, and native multi-token-prediction (MTP) heads. In a reasoning post-training workload at 8B scale, speculative decoding speeds up rollout generation by up to 1.8$\times$ and the overall RL step by up to 1.4$\times$ without changing learning dynamics, and the gains carry over to a 30B mixture-of-experts policy. Our measurements show that acceptance length alone does not determine speedup, since standalone and $n$-gram drafts are slower than autoregressive decoding despite non-trivial acceptance lengths, and that under asynchronous RL speculative decoding shifts the optimal GPU allocation toward training, making the best speculative configuration up to 2.0$\times$ faster than the best non-speculative one at a fixed GPU budget. Using a performance simulator, we project up to 2.2$\times$ end-to-end training speedup at 235B scale.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Hayate Iso, Tiyasa Mitra, Sudipta Mondal, Rasoul Shafipour, Venmugil Elango, Terry Kong, Yuki Huang, Seonjin Na, Izzy Putterman, Benjamin Chislett, Maor Ashkenazi, Joseph Guman, Gerald Shen, Tugrul Konuk, Ashwath Aithal, Ritika Borkar, Ran Zilberstein, Bita Rouhani
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
