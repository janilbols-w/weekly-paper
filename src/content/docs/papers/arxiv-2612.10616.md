---
title: "JoyInside-Perception-VL: Two-Stage Predictive-Encoder Self-Distillation for Codec-Based Video-Language Models"
description: "Vision-language models (VLMs) have made substantial progress in video understanding and can support proactive interaction by interpreting successive visual observations."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.10616) · [PDF](https://arxiv.org/pdf/2612.10616)

## 一句话摘要

Vision-language models (VLMs) have made substantial progress in video understanding and can support proactive interaction by interpreting successive visual observations.

## 为什么值得关注

待编辑增强。

## 摘要原文

Vision-language models (VLMs) have made substantial progress in video understanding and can support proactive interaction by interpreting successive visual observations. However, encoding each frame independently can increase response latency by introducing redundant visual tokens for unchanged scene content. The challenge is to reduce this redundancy while preserving subtle changes that reveal brief actions or state transitions. We introduce JoyInside-Perception-VL, a codec-based VLM that retains native visual tokens for reference frames and represents predictive frames with compact tokens encoding motion and prediction residuals. We train Qwen3.5-9B as a full-frame teacher for video understanding using supervised fine-tuning followed by group relative policy optimization. The student inherits the teacher's frozen backbone, and two-stage self-distillation updates only the student's predictive encoder (P-tokenizer). Without question-answer annotations, Stage A aligns the student's final-layer hidden state at the end of each predictive frame with the teacher's state at the corresponding frame boundary. Stage B distills the teacher's next-token distributions on shared prefixes from annotated or student-generated responses and minimizes cross-entropy on annotated answers. On seven of the nine video understanding benchmarks, the student's accuracy is within one percentage point of the teacher's. In a separate evaluation on 1,200 examples, the student uses 84.23% fewer visual tokens than the teacher. Under a shared per-example visual-token cap, its aggregate weighted score exceeds that of the strongest compression baseline by 3.04 percentage points. With reference frames and token count held fixed, replacing predictive tokens with those from another video reduces accuracy more on motion-dependent questions than on questions about static content.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：YuJia Hu, LuYao Wang, JingYi Yuan, JingFu Sun, GangYi Li, ChenJun Ma, Ge Gao, JiaJun Liu, JiaWei Han, ZongHao Qi, TingTing Gao, JianYong Wang, Xu Yang
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
