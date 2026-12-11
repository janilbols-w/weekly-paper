---
title: "ELIAS: Efficient LLM Inference via Adaptive Speculative Decoding in the Collaborative Edge-Cloud Continuum"
description: "Nowadays, LLMs are transforming smart mobile applications but demand high-quality, efficient responses."
---

**评分：50/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.13901) · [PDF](https://arxiv.org/pdf/2612.13901)

## 一句话摘要

Nowadays, LLMs are transforming smart mobile applications but demand high-quality, efficient responses.

## 为什么值得关注

待编辑增强。

## 摘要原文

Nowadays, LLMs are transforming smart mobile applications but demand high-quality, efficient responses. Edge computing is a solution, yet existing methods (model compression, distributed partitioned LLM inference) often compromise either response quality or efficiency. To this end, we reposition speculative decoding for robust and efficient LLM inference at the collaborative edge-cloud continuum. A lightweight edge-based draft LLM generates candidate tokens, which a powerful cloud-based target LLM batch-verifies to preserve cloud LLM-level output quality. However, naively deploying speculative decoding at edge-cloud falls short in: (1) suboptimal edge draft LLM configurations can waste local computations and slow candidate token generation, impairing end-to-end speculative decoding throughput; (2) it is non-trivial to sustain high-performance speculative decoding in dynamic edge-cloud environments. Therefore, we propose ELIAS (Efficient LLM Inference via Adaptive Speculative Decoding) in collaborative edge-cloud. ELIAS learns the user-query pattern and the speculative decoding behavior on heterogeneous edge devices, based on which edge draft LLM deployment decisions are made by solving a per-edge optimization problem. Furthermore, ELIAS includes a distributed, workload-aware mechanism to tune the edge speculative decoding length at runtime with theoretically-provable close-to-optimal performance guarantees. Experimental results demonstrate that ELIAS improves speculative edge-cloud decoding throughput, reaching 1.48x speedup in different situations over key baselines.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Songyuan Li, Ahmed M. Abdelmoniem
- 发布：2026-12-08；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
