---
title: "MLLM-as-an-Annotator: Online Video Annotation for On-Policy Self Distillation"
description: "On-policy self-distillation (OPSD) post-trains a model with token-level supervision from the model itself."
---

**评分：46/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.40814) · [PDF](https://arxiv.org/pdf/2611.40814)

## 一句话摘要

On-policy self-distillation (OPSD) post-trains a model with token-level supervision from the model itself.

## 为什么值得关注

待编辑增强。

## 摘要原文

On-policy self-distillation (OPSD) post-trains a model with token-level supervision from the model itself. However, the model serves as the teacher only when given privileged information from human-annotations. These annotations are costly for video and are fixed before training, so the student continues to train on questions that are already answered correctly. We propose MLLM-as-an-Annotator, an online data generation loop in which a multimodal large language model (MLLM) annotates raw videos at every training step. The MLLM annotator generates questions, pseudo-answers, and privileged information, which replace the human annotations that OPSD requires. The student and the MLLM annotator form a closed loop: the student is trained on the generated annotations, and the MLLM annotator is trained on feedback from the current student. Without any human annotation, our method improves Qwen3-VL-4B by 3.7 points on average across 10 video benchmarks, achieves the best results on all of them. Our method also outperforms OPSD trained on human annotations. These results suggest that the annotations for video post-training can be learned during training rather than collected in advance.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Jiwook Kim, Jinwoo Lee, Byunghyun Jeon, Hyunjung Shim
- 发布：2026-11-30；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/kaist-cvml/MLLM_as_an_Annotator](https://github.com/kaist-cvml/MLLM_as_an_Annotator)
- 阅读深度：metadata
