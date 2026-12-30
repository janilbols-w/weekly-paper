---
title: "HAPC: History-Aware Probe Correction for Query-Agnostic KV Cache Compression"
description: "Large language models increasingly answer many questions about the same long document, such as a report, a codebase or a chat history."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.42997) · [PDF](https://arxiv.org/pdf/2612.42997)

## 一句话摘要

Large language models increasingly answer many questions about the same long document, such as a report, a codebase or a chat history.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models increasingly answer many questions about the same long document, such as a report, a codebase or a chat history. To do so, they keep an internal memory of the document, the key-value (KV) cache, which grows with the document and can take gigabytes of GPU memory. Compressing this cache once and reusing it for every question saves memory, but it forces a hard choice: what to keep, before any question is known. Current methods make this choice with stand-in objectives, such as how well the model can reconstruct the document, rather than how well it can answer questions about it. We show that this choice is often miscalibrated: KVzip, the strongest such method in our tests, concentrates its memory on a few attention heads that copy text and leaves many others almost empty. We propose HAPC (History-Aware Probe Correction), a simple, training-free fix. Before compressing, the model reads the document with five generic questions, such as "What is this document mainly about?", whose attention shows where the model looks when it answers questions. HAPC uses this signal to correct an existing compression method at exactly the same memory. Across five open models (3B-12B parameters) and four benchmarks, HAPC raises KVzip's average accuracy at 20% of the original memory from 80.4% to 89.2%, for about 10% extra one-time compute per document. It raises average accuracy for every model we test, with the largest gains on long documents, where compression is hardest. Our analysis also yields a simple lesson: giving every head a small minimum share fixes much of the budget problem, and the probe questions add most by choosing which parts of the document each head keeps.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Shesadree Priyadarshani, Jessica Sena, Parisa Rashidi, Andrea Ramirez Salgado
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
