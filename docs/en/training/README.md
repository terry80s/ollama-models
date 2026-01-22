# AI 训练流程篇 (Training)

了解 AI 是如何“炼”成的。本篇将介绍从数据准备到模型训练再到评估的完整流水线。

## 📝 内容大纲

*   **[训练流水线 (Pipeline)](pipeline.md)**: 详细拆解训练步骤。
*   **[微调技术 (Fine-tuning)](fine_tuning.md)**: 介绍 LoRA, QLoRA 等高效微调方法。

## 🔄 训练三阶段

1.  **预训练 (Pre-training)**
    *   **目标**: 让模型通过海量文本学习语言规律和世界知识。
    *   **资源**: 需要成千上万张 GPU，耗时数月。
    *   **产出**: Base Model (基座模型)。

2.  **指令微调 (Instruction Tuning / SFT)**
    *   **目标**: 让模型学会听懂指令，按要求回答问题。
    *   **资源**: 单张或少量 GPU 即可完成。
    *   **产出**: Instruct / Chat Model (对话模型)。

3.  **人类反馈强化学习 (RLHF / DPO)**
    *   **目标**: 对齐人类价值观，减少有害输出，提高回复质量。
    *   **方法**: Reward Model, PPO, DPO。
