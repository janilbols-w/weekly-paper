---
title: "MemGist: Towards Autonomous Hybrid Memory for Large Language Models"
description: "The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.45943) · [PDF](https://arxiv.org/pdf/2612.45943)

## 一句话摘要

The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms.

## 为什么值得关注

待编辑增强。

## 摘要原文

The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms. Recent work has explored native memory architectures that integrate memory operations into the LLM's own computation, enabling efficient and end-to-end trainable memory management. However, existing native memory architectures often suffer from information loss due to latent compression and limited adaptability due to predefined memory management strategies. To address these challenges, we propose MemGist, a native memory architecture featuring hybrid memory representations and autonomous memory management. MemGist encodes historical information into contextualized hidden states of selected memory tokens that serve both as compact working representations and as native indices for retrieving paired verbatim text, balancing efficiency and information fidelity. Through dedicated memory tokens, MemGist autonomously determines what to retain, when to recall latent memories, and when to retrieve verbatim details, enabling adaptive memory management across diverse scenarios. Through three stages of supervised fine-tuning, MemGist progressively learns to encode and utilize latent memories, autonomously manage memory storage and recall, and retrieve verbatim details when needed. We then employ reinforcement learning to further explore and refine memory management strategies. Across diverse benchmarks, MemGist outperforms other native memory architectures. With a 128K-token history, MemGist achieves a $3.66\times$ decoding speedup over the full KV cache baseline. Further analysis also shows that MemGist exhibits strong contextualized recall capabilities. These results demonstrate the effectiveness and efficiency of MemGist in long-term memory tasks.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Kaining Liu, Wuqiang Zheng, Xiang Yu, Wenjie Wang, Sunhao Dai, Xinyu Lin, Siqi Wu, Yang Zhang, Fuli Feng, Xiangnan He
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
