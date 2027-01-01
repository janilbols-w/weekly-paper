---
title: "摩尔线程 MDC 2026 · 大模型推理与超节点简报"
description: "摩尔线程于 12 月 29 至 30 日在北京中关村国际创新中心举办 MUSA 开发者大会。主旨演讲发布了面向云端训推的 MTT S6000 与 C256 超节点、面向数据中心推理的 MTT T1000 与 C32 超节点，以及 MUSA 6 软件栈。两天的工程议程覆盖 vLLM/SGLang 模型接入、推测解码、跨集群 Prefill/Decode 分离、KV Cache 分层、MoE 通信和超节点运维。"
---

> **2026-12-29 — 2026-12-30 · 北京，中国**
> 状态：<span class="event-status event-status--archived"><span aria-hidden="true">⚪</span> 已归档</span> · 重点议程 10 项 · 更新于 2027-01-01

[会议官网](https://www.bagevent.com/event/9290649) · [主办方公开议程](https://www.bagevent.com/event/9290649)

## 一分钟结论

摩尔线程于 12 月 29 至 30 日在北京中关村国际创新中心举办 MUSA 开发者大会。主旨演讲发布了面向云端训推的 MTT S6000 与 C256 超节点、面向数据中心推理的 MTT T1000 与 C32 超节点，以及 MUSA 6 软件栈。两天的工程议程覆盖 vLLM/SGLang 模型接入、推测解码、跨集群 Prefill/Decode 分离、KV Cache 分层、MoE 通信和超节点运维。

这次发布把异构推理的两条路径放到同一现场。厂商提出由 S5000 承担 Prefill、S6000 承担 Decode，也推出面向推理的 T1000/C32。两种形态都需要结合请求分布、KV 传输开销和框架支持评估。比较时应固定模型、精度和输入输出分布，观察相同 TTFT 与 TPOT 目标下的有效吞吐，并同时记录 P95 时延、缓存命中率和跨节点链路开销。

## 当前阶段

本次命中 `event_week`，会期为 12 月 29 至 30 日，含会前后各 3 天的扫描窗口为 12 月 26 日至 1 月 2 日。公司 12 月 29 日披露称，新品处于客户技术对接与订单需求沟通阶段，十万卡级智算集群方案仍待商业化验证。中关村科学城的会后通报确认了发布内容，并转述现场性能估算。公开材料尚缺可核验的完整基线配置、测试负载与时延约束。

## 关键议程

| 环节 | 日期 / 地点 | 工程观察 |
|---|---|---|
| [主旨发布与 MUSA 硬件、软件路线](https://www.ncsti.gov.cn/kjdt/scyq/zgckxc/zgcdt/202612/t20261230_270932.html) | 2026-12-29 09:35–12:00<br>畅春厅（1 层） | 张建中发布 S6000/C256、T1000/C32 和 MUSA 6，并介绍以超节点为扩展单元的夸娥（KUAE）方案。C32 由 32 张 T1000 组成，厂商称其具备 6 TB 统一编址显存。该规格可用于估算模型和 KV Cache 容量，远端显存访问代价仍需实测。 |
| [SGLang 生产推理的 KV Cache 架构](https://www.bagevent.com/event/9290649) | 2026-12-29 15:00–15:30<br>106（1 层） | SGLang 维护者黄章衡以 Agent 负载下的 KV Cache 管理为主线。SGLang 上游指南已给出 MUSA 平台和 S5000 的部署入口，具体后端、模型及缓存特性仍需按版本核验。 |
| [vLLM 的新模型首日支持与性能演进](https://www.bagevent.com/event/9290649) | 2026-12-29 15:30–16:00<br>106（1 层） | vLLM 贡献者温国鸿讨论开源模型接入和性能迭代。摩尔线程的 vLLM-MUSA 发布记录提供 S5000 的模型级部署配置，可用来核对已发布镜像、支持精度和算子路径。 |
| [Miles 后训练框架](https://www.bagevent.com/event/9290649) | 2026-12-29 16:00–16:30<br>畅春厅 B+C（1 层） | RadixArk 的 Zhichen Zeng 介绍 Miles，公开项目定位为 LLM 和 VLM 的强化学习后训练框架。议程可与异步训练和 rollout 的资源配比一并阅读，现场采用的 GPU 配置与端到端吞吐尚无公开可复核材料。 |
| [MUSA 上的推测解码](https://www.bagevent.com/event/9290649) | 2026-12-29 16:00–16:30<br>106（1 层） | 摩尔线程研发专家无明介绍推测解码在 MUSA 上的实践。可结合 vLLM-MUSA 的部署配置核验支持范围，重点比较不同 batch 下的接受率、验证开销和 TPOT。 |
| [S5000 上的 DeepSeek-V4-Flash 优化](https://www.bagevent.com/event/9290649) | 2026-12-29 16:55–17:20<br>G03-A（地下一层） | 摩尔线程的孙心顺意在算子编程与模型优化专场分享 S5000 实践。公开 vLLM-MUSA 发布记录可核对长上下文 Prefill、稀疏 MLA 和注意力开发进展。具体优化应以对应 checkpoint 与软件版本的复测结果为准。 |
| [C256 超节点的计算、互联与存储](https://www.bagevent.com/event/9290649) | 2026-12-30 09:30–12:00<br>103（1 层） | 专场覆盖服务器向超节点扩展、节点内外互联、存储供数和液冷。对于 MoE 训练与推理，公开拓扑、跨节点 all-to-all 的尾部时延和故障对有效吞吐的影响仍是判断规模扩展能力所需的证据。 |
| [跨集群异构 Prefill/Decode 分离](https://www.bagevent.com/event/9290649) | 2026-12-30 11:00–11:30<br>106（1 层） | 无问芯穹的毛秋力讨论跨集群的异构部署。验证部署收益时，需要把 KV 跨节点传输、两侧排队和负载不平衡带来的耗时纳入端到端比较。 |
| [LMCache 的 MUSA 集成](https://www.bagevent.com/event/9290649) | 2026-12-30 11:30–11:50<br>106（1 层） | 维护者毛宝龙和郑春晓介绍统一 KV Cache 管理层。LMCache 的公开跟踪记录列出了 vLLM-MUSA connector、原生传输和多进程数据路径，并将 SGLang-MUSA 集成标为进行中。部署前可据此核对框架、数据路径和版本。 |
| [MT-DeepEP 与 MoE 通信](https://www.bagevent.com/event/9290649) | 2026-12-30 11:30–12:00<br>G03-A（地下一层） | 摩尔线程的 Jenson 在性能诊断与优化专场介绍集合通信的演进。要判断它对 MoE serving 的影响，需在明确的专家分布、并行策略与拓扑下量测 token 分发、合并及计算重叠。 |

## 来源与核验范围

- [摩尔线程主办方公开议程](https://www.bagevent.com/event/9290649)（核验于 2027-01-01；核验两天会期、会场、主旨和分论坛的北京时间及讲者）。
- [摩尔线程新品披露公告（2026-048）](https://static.cninfo.com.cn/finalpage/2026-12-29/1225752532.PDF)（核验于 2027-01-01；核验 S6000、T1000 的产品定位和新品、十万卡级方案的商业化阶段）。
- [中关村科学城会后通报](https://www.ncsti.gov.cn/kjdt/scyq/zgckxc/zgcdt/202612/t20261230_270932.html)（核验于 2027-01-01；核验现场发布的 C256、C32 与 MUSA 6，并区分产品规格与厂商性能估算）。
- [摩尔线程开发者平台](https://developer.mthreads.com/)（核验于 2027-01-01；核对活动后公开门户列示的独立 SDK 发布记录，最近一条为 12 月 23 日的 MUSA SDK 5.3.0）。
- [vLLM-MUSA 发布记录](https://github.com/MooreThreads/vllm-musa/releases)（核验于 2027-01-01；核对 S5000 部署配置与推测解码、长上下文 Prefill 和稀疏注意力路径）。
- [SGLang 上游 MUSA 平台指南](https://github.com/sgl-project/sglang/blob/main/docs/docs/hardware-platforms/mthreads_gpu.mdx)（核验于 2027-01-01；核对 S5000 驱动、运行时与平台安装入口）。
- [LMCache 上游 MUSA 支持跟踪](https://github.com/LMCache/LMCache/issues/3553)（核验于 2027-01-01；核验 vLLM-MUSA 和 SGLang-MUSA 集成各自的进度）。
- [RadixArk Miles 项目](https://github.com/radixark/miles)（核验于 2027-01-01；核验公开框架的用途和研究材料入口）。

- 触发类型：`event_week`；来源摘要：`bcb62b0f0472`。
- 本页依据主办方的公开日程，从两天的演讲和分论坛选取与大模型推理及 AI 基础设施直接相关的环节。场次均为北京时间（UTC+8）。本次是行业活动简报，论文与评分计数均为零。
- 发布状态依据会后通报和公司披露。厂商公布的显存、卡数等规格可作为配置线索。跨厂商性能估算需要公开基线、精度、请求分布、并发和实际 SLO 才能复核。十万卡级为技术方案口径，实际部署规模以公司后续披露为准。
- MUSA 6 是发布会上公布的软件栈。实际部署所需 SDK、驱动、镜像及框架特性依各项目的发布记录和兼容性说明核验；公开资料暂不足以确认所有会上展示的组合已可部署。
