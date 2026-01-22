# AI 训练流水线 (Training Pipeline)

训练一个大模型（LLM）通常分为三个主要阶段。了解这个流程有助于你理解模型的能力边界。

## 1. 数据准备 (Data Preparation)

这是最耗时也是最重要的一步。"Garbage In, Garbage Out"（垃圾进，垃圾出）在 AI 领域绝对适用。

*   **数据收集**: 从网络爬取 (Common Crawl)、购买版权数据、使用公开数据集。
*   **数据清洗 (Cleaning)**: 去除乱码、广告、非目标语言内容。
*   **去重 (Deduplication)**: 即使是轻微的重复也会降低模型性能。
*   **分词 (Tokenization)**: 将文本转换成模型能理解的数字序列 (Tokens)。

## 2. 预训练 (Pre-training)

这是让模型“学会说话”和获得世界知识的阶段。

*   **任务**: Next Token Prediction (预测下一个词)。例如给模型看“今天天气真”，让它预测“好”。
*   **规模**: 通常需要数万亿 (Trillions) 个 Token 的数据。
*   **算力**: 需要成百上千张高端 GPU (如 A100/H100) 并行计算数月。
*   **产出**: Base Model (基座模型)。此时模型只会续写文本，不会回答问题（或者回答得不符合人类习惯）。

## 3. 微调 (Fine-tuning) & 对齐 (Alignment)

这是让模型“学会听话”的阶段。

*   **指令微调 (SFT)**: 使用高质量的问答对数据（如 `<User>问题 <AI>答案`）进行训练，教会模型对话模式。
*   **RLHF (Reinforcement Learning from Human Feedback)**:
    1.  训练一个 Reward Model (奖励模型) 来给模型的回答打分。
    2.  使用 PPO 等算法，让模型最大化得分（即更符合人类偏好）。
*   **产出**: Instruct / Chat Model (可用模型)。
