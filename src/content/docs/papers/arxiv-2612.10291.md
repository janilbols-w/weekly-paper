---
title: "AI Token Economics: A Cross-Layer Cost Model for LLM Inference on GPU, Optical, and CXL Memory Infrastructure"
description: "Investment in AI serving infrastructure is justified by two outcomes: the productivity generative AI adds to the economy and the return the infrastructure earns."
---

**评分：51/100** · AI 基础设施 > 集群与资源系统 > 资源解耦

[论文原文](https://arxiv.org/abs/2612.10291) · [PDF](https://arxiv.org/pdf/2612.10291)

## 一句话摘要

Investment in AI serving infrastructure is justified by two outcomes: the productivity generative AI adds to the economy and the return the infrastructure earns.

## 为什么值得关注

待编辑增强。

## 摘要原文

Investment in AI serving infrastructure is justified by two outcomes: the productivity generative AI adds to the economy and the return the infrastructure earns. Both depend on the token price, which over time must at least cover the cost of producing a token. We model that cost for large language model inference. Our cross-layer analytical model expresses the architecture, system, and hardware layers in one set of step-time, throughput, and cost equations, and derives cost per token from annuitized capital, operating expense, and utilization. Built from DeepSeek's published data, it reproduces the throughput per GPU and cost per token of the DeepSeek-V3/R1 production deployment within about 7%. Against fourteen results from ten other papers, it closely reproduces the KV-quantization, MLA throughput, and CXL latency results and deviates more where a gain depends on the paper's own baseline. On this GPU baseline, we add an optical processing unit (OPU), a Compute Express Link (CXL) memory pool, and processing-near-memory (PNM), and sweep their design parameters and the cost inputs. Three findings emerge. First, cost per token is capital-intensive and falls mainly through fuller use of installed capacity: utilization, GPU price, and service life matter as much as most hardware levers, and the largest savings come from concurrency, prefix caching, and sizing prefill to demand. Second, each extension is cost-effective only where it relieves the binding term, which the workload's context length and concurrency determine: the OPU on prefill compute, the CXL memory pool on prefix-cache capacity, and PNM on decode bandwidth when decode reads selected KV pages from the pool. Third, each saving holds only up to a device threshold: the OPU's circuit efficiency, the pool's memory price, and the memory bandwidth available to the PNM processor.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 15 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: cxl memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Guang (Kevin), Yuan (Jensen), Qisheng (Jensen), Yang
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
