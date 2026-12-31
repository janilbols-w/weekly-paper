---
title: "Sol-Attn2: Unifying Attention Sparsification and Quantization for Efficient Video Generation"
description: "Diffusion Transformers are the foundation of video generation, yet their inference efficiency is bottlenecked by quadratic attention over long sequences."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.45446) · [PDF](https://arxiv.org/pdf/2612.45446)

## 一句话摘要

Diffusion Transformers are the foundation of video generation, yet their inference efficiency is bottlenecked by quadratic attention over long sequences.

## 为什么值得关注

待编辑增强。

## 摘要原文

Diffusion Transformers are the foundation of video generation, yet their inference efficiency is bottlenecked by quadratic attention over long sequences. Attention sparsification and quantization are primary acceleration levers, yet naively combining them on frontier Blackwell GPUs (e.g., B300) fails to compound speedups: once block sparsity and 4-bit matmuls slash compute time, latency is dominated by softmax overhead and I/O-heavy per-block key smoothing, which is essential for preserving quantization accuracy. We observe that the token-to-block coarse scores required for per-block key smoothing match those of unselected-block centroid approximation. Building on this insight, \mbox{we present \textbf{\textcolor{nvidiagreen}{\textit{\ourmethod{}}}}}, an attention mechanism co-designing sparsification and 4-bit quantization. The core of \ourmethod{} is \mbox{\textbf{exact-or-approximate}} execution and \textbf{approximation as smoothing}. In one online-softmax pass, on-chip coarse scores partition key blocks into two paths: unselected blocks reuse them for centroid approximation, while selected blocks run 4-bit attention and fold them back as key-smoothing compensation for residual quantization with zero extra HBM I/O. Furthermore, to remove the softmax bottleneck, we convert attention scores directly into NVFP4 probabilities via subnormal-mapped encoding, bypassing slow special-function units with high fidelity. On NVIDIA B300, \mbox{\ourmethod{}} accelerates 10\,s MiniMax~H3 video generation at 80\% sparsity by \textbf{8.3$\times$} in attention and \textbf{1.62--2.05$\times$} end-to-end training-free. It also speeds up 2K video refinement by \textbf{3.32$\times$} and 4K image editing by \textbf{1.38$\times$} while preserving quality. Combined with Sol-Engine and W4A4 QAD, it accelerates 10\,s video generation by \textbf{4.69$\times$} (\textbf{13.3\,s}).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Haopeng Li, Jingyu Xin, Jincheng Yu, Junsong Chen, Yitong Li, Duomin Wang, Ruihua Zhang, Zhiyu Cheng, Zeke Xie, Song Han, Enze Xie
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
