---
title: "Prompt-Based Speculative Decoding for Grammatical Error Correction"
description: "该工作面向文法纠错，从输入提示中提取候选片段进行推测解码，并提出按源文本位置消除 n-gram 匹配歧义的 PAN-SD；在解码器式 LLM、三种语言和批量服务设置下系统比较了提示草拟与草拟模型方案。"
---

**评分：57/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.01605) · [PDF](https://arxiv.org/pdf/2612.01605)

## 一句话摘要

该工作面向文法纠错，从输入提示中提取候选片段进行推测解码，并提出按源文本位置消除 n-gram 匹配歧义的 PAN-SD；在解码器式 LLM、三种语言和批量服务设置下系统比较了提示草拟与草拟模型方案。

## 为什么值得关注

它展示了编辑型任务可利用输入与输出高度重合的结构，在不维护额外草拟模型的情况下加速精确解码，并把提示式推测从单请求实验扩展到批量服务场景。

## 摘要原文

Speculative decoding accelerates LLM inference by drafting tokens that the target model verifies in parallel, making the output exactly the same as with standard decoding. Grammatical error correction (GEC) is a natural fit -- the output largely reuses spans of the input, so drafts can be taken from the prompt itself. Prior work on prompt-based speculation for GEC, most notably aggressive decoding (AD), targets seq2seq models evaluated only at batch size 1. We present the first systematic study of prompt-based speculative decoding for GEC with decoder-only LLMs under batched serving, covering aggressive decoding and n-gram drafting across English, German and Ukrainian document-level datasets and batch sizes up to 128. Prompt-based drafting reaches a 12.24x speedup at batch size 1, whereas a draft-model baseline is slower than autoregressive decoding in 53 of 60 configurations. We further introduce PAN-SD, a position-aware variant of n-gram drafting that breaks ties among equally long matches by alignment with the source rather than earliest occurrence. It improves the acceptance rate in all configurations and throughput in most, at no additional cost. We release our code, data and models.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 14 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- quantitative claim detected
- code/artifact link detected
- 限制：评测集中于三种语言的文法纠错，收益依赖批大小和输入可复用程度；对开放式生成、更多模型与不同服务硬件的适用性仍需验证。

## 元数据

- 作者：Ryszard Staruch, Filip Graliński
- 发布：2026-12-01；更新：2026-12-02
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/richardxoldman/gec-speculative-decoding](https://github.com/richardxoldman/gec-speculative-decoding)
- 阅读深度：abstract
