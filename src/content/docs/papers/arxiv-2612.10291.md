---
title: "AI Token Economics: A Cross-Layer Cost Model for LLM Inference on GPU, Optical, and CXL Memory Infrastructure"
description: "提出一个贯通架构、系统与硬件层的 LLM 推理单位 Token 成本模型，把步时、吞吐、资本开支、运营开支和利用率纳入统一方程，并用 DeepSeek 生产数据及既有论文结果进行校验。模型进一步比较 GPU 基线与光学处理单元、CXL 内存池和近存计算方案，指出不同扩展只有在缓解工作负载的主导瓶颈时才具备成本效益。"
---

**评分：51/100** · AI 基础设施 > 集群与资源系统 > 资源解耦

[论文原文](https://arxiv.org/abs/2612.10291) · [PDF](https://arxiv.org/pdf/2612.10291)

## 一句话摘要

提出一个贯通架构、系统与硬件层的 LLM 推理单位 Token 成本模型，把步时、吞吐、资本开支、运营开支和利用率纳入统一方程，并用 DeepSeek 生产数据及既有论文结果进行校验。模型进一步比较 GPU 基线与光学处理单元、CXL 内存池和近存计算方案，指出不同扩展只有在缓解工作负载的主导瓶颈时才具备成本效益。

## 为什么值得关注

它把并发、前缀缓存、Prefill 容量规划和资源解耦等技术选择直接映射到单位 Token 成本，适合用于服务系统优化排序和基础设施投资评估，也提醒团队利用率、设备价格与服役周期可能不亚于单项硬件改进。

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
- 限制：结论来自解析模型和公开数据，且对上下文长度、并发度、设备价格与性能假设敏感；当对比论文依赖各自基线时复现偏差更大，因此不能替代目标业务上的端到端测量与成本核算。

## 元数据

- 作者：Guang, Yuan, Qisheng, Yang
- 发布：2026-12-07；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：abstract
