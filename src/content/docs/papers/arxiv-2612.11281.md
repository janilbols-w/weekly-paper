---
title: "Where the Weights Are: Embedding-Aware Pruning, Distillation, and Quantization of BiLSTM Sentiment Classifiers for CPU Deployment"
description: "在统一协议下比较 BiLSTM 情感分类器的剪枝、词嵌入压缩、蒸馏和 INT8 量化，发现高稀疏率并不必然缩小存储模型，而词表缩减能更直接压低由嵌入表主导的体积。实验中，词表缩减结合 INT8 的简单流水线优于完整组合方案，并通过 ONNX 获得更低的单线程 CPU 推理延迟。"
---

**评分：60/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.11281) · [PDF](https://arxiv.org/pdf/2612.11281)

## 一句话摘要

在统一协议下比较 BiLSTM 情感分类器的剪枝、词嵌入压缩、蒸馏和 INT8 量化，发现高稀疏率并不必然缩小存储模型，而词表缩减能更直接压低由嵌入表主导的体积。实验中，词表缩减结合 INT8 的简单流水线优于完整组合方案，并通过 ONNX 获得更低的单线程 CPU 推理延迟。

## 为什么值得关注

这项工作强调部署优化应以实际文件大小、精度和端侧延迟衡量，而不是只看稀疏率等代理指标；对嵌入占比高的模型，先识别参数与访存的真实主导项，可能比叠加多种压缩技术更有效。

## 摘要原文

Deep learning models perform well across many tasks, but they are computationally heavy and memory-hungry, which makes them difficult to deploy on edge devices such as phones and embedded boards. Model compression aims to make these models smaller and faster while keeping nearly the same accuracy, through pruning, knowledge distillation, and quantization. However, these techniques are usually evaluated in isolation and judged by proxies such as sparsity rather than by the file size and latency that deployment depends on. In this paper, we build a complete compression pipeline and evaluate it end to end, using sentiment analysis as the test case: a BiLSTM classifier with 1.45 million parameters, 88 percent of them in a word-embedding table, trained on two million Amazon reviews. Under one controlled protocol, we compare lottery-ticket pruning, five embedding-compression strategies, three distillation objectives, and four INT8 quantization paths. Pruning 97 percent of the recurrent and dense weights costs only 0.27 accuracy points but does not shrink the stored model, whereas reducing the vocabulary cuts model size 3.4 times for 0.14 points. Combined, the two cost almost double the sum of their individual costs, and distillation recovers only part of the loss. We also make bidirectional LSTMs exportable to ONNX, giving INT8 inference 3.6 times faster than PyTorch's own INT8. Finally, the simplest pipeline, vocabulary reduction followed by INT8 quantization, outperforms the full pipeline, producing a model 4.7 times smaller with nearly equal accuracy (94.14 versus 94.33 percent) and 0.90 ms latency on a single CPU thread.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 24 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation, pruning, sparsity
- quantitative claim detected
- code/artifact link detected
- 限制：评测对象是 Amazon 评论上的 BiLSTM 分类器，而非 Transformer 或大语言模型，且延迟结果来自单线程 CPU；因此对现代 LLM、不同任务和硬件的可迁移性仍需单独验证。

## 元数据

- 作者：Dharmendra Singh Chaudhary, Bipin Kumar Marasini, Kohinoor Dallakoti, Ramesh Kathayat, Binod Sapkota
- 发布：2026-12-07；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/Bipin-km/bilstm-sentiment-compression](https://github.com/Bipin-km/bilstm-sentiment-compression)
- 阅读深度：abstract
