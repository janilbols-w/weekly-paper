---
title: "Atrium: Toward Oracle-Level KV Cache Management"
description: "Agentic sessions resend their whole history every turn, so nearly all of a turn's input tokens were already processed in an earlier turn."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.38356) · [PDF](https://arxiv.org/pdf/2612.38356)

## 一句话摘要

Agentic sessions resend their whole history every turn, so nearly all of a turn's input tokens were already processed in an earlier turn.

## 为什么值得关注

待编辑增强。

## 摘要原文

Agentic sessions resend their whole history every turn, so nearly all of a turn's input tokens were already processed in an earlier turn. In disaggregated LLM serving, prefill recomputes every input token whose key-value (KV) state is no longer cached. Throughput is therefore bounded by the cache hit rate, and the hit rate by how many distinct KV blocks the system keeps where prefill can read them. Existing caches do not manage the GPU and host memory of a system as one cache. An engine's cache is private to one server, a shared store behind the engines holds a running turn's KV two or three times, and decode GPUs discard the KV they have just received or keep it for their own instance. We observe that disaggregated serving already performs the data movement that an exclusive cache hierarchy needs, because it hands every prompt's KV from prefill to decode. Atrium makes the copy that decode receives the single main copy of each block, so storing a turn moves no bytes and a running request's KV is counted once. One directory places, demotes and evicts these copies across the HBM and host memory of both phases, and any prefill GPU reads them with one-sided transfers. We take as the goal the oracle bound, the hit rate of one cache with the system's KV capacity, reached with zero overhead, together with the throughput that prefill allows at that hit rate. On two engines and two NVL72 systems, the measured hit rate reached 99.1-100.0% of the oracle hit rate, and with decode saturated, Atrium changed the decode step time by less than 1%. On GB300 NVL72, the maximum throughput of TensorRT-LLM with Atrium was 1.48x that of TensorRT-LLM without Atrium. On Vera Rubin NVL72, the maximum throughput of SGLang with Atrium was 1.68x that of SGLang without Atrium.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yangmin Li, Mingyuan Ma, Zheyu Fu, Yueying Li, Pantea Zardoshti, Balaram Buddharaju, Patrice Castonguay, Kaixi Matteo Chen, Pietro Cicotti, Kaunil Dhruv, Akhil Goel, Jacob Hinkle, Grace Ho, Peiheng Hu, Po-Han Huang, Chien-Chun Hung, Wonchan Lee, Kyle Liang, Julien Lin, Simeng Liu, Liqiang Lu, Ashwin Nanjappa, Zachary Patel, Rohith Reddy Rachala, Rajasi Saha, Alex Settle, Fan Shi, Iman Tabrizian, Jun Wan, Shu Wang, Xiao Wang, Yiqi Xue, Shu-Hao Yeh, Dongfeng Yu, Chulian Zhang, Guiju Zhang, Octi Zhang, Yanxin Zhang
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
