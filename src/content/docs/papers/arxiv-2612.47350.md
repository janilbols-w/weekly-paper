---
title: "ShaderArt: Image-Conditioned Shader Code Generation with Vision-Language Models"
description: "Vision-language models can now translate an image directly into working code, from UI mockups to vector graphics, but one visual domain resists this progress: shaders, the small GPU programs that compute per-pixel color."
---

**评分：42/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](https://arxiv.org/abs/2612.47350) · [PDF](https://arxiv.org/pdf/2612.47350)

## 一句话摘要

Vision-language models can now translate an image directly into working code, from UI mockups to vector graphics, but one visual domain resists this progress: shaders, the small GPU programs that compute per-pixel color.

## 为什么值得关注

待编辑增强。

## 摘要原文

Vision-language models can now translate an image directly into working code, from UI mockups to vector graphics, but one visual domain resists this progress: shaders, the small GPU programs that compute per-pixel color. We show that state-of-the-art models, including GPT and Gemini, generate compiling shader code that bears little visual resemblance to the target image, even for simple gradient-filled compositions. This failure persists because nothing in these models' training ever exposes them to how their code actually renders; standard supervision optimizes code as text, never as a function of its visual output. We introduce ShaderArt, a vision-language model trained to close this gap. Starting from Qwen2.5-VL-7B, we apply LoRA fine-tuning followed by reinforcement learning via Group Relative Policy Optimization (GRPO), using a render-and-compare CLIP reward that gives the model direct visual feedback unavailable through text-only supervision. Within each GRPO group, we find that restricting the policy gradient to only the highest- and lowest-scoring completions, neutralizing the less informative middle, improves training more than reinforcement learning alone. To support this work, we release ShadeSet, the first dataset built for image-conditioned shader generation, pairing 180,000 procedurally generated OpenGL Shading Language (GLSL) shaders with their rendered output across static and animated compositions. On ShadeSet's test shaders, ShaderArt reduces CLIP distance by 61.1% and pixel-wise L1 distance by 30.7% relative to GPT-5.5, our strongest zero-shot commercial baseline, with even larger gains on animated shaders. These results indicate that visual grounding, not code fluency, is the primary bottleneck separating current VLMs from genuinely image-conditioned shader authoring.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: code generation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Leeyam Gabay, Michael Werman
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
