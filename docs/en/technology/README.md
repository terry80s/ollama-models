# AI 技术篇 (Technology)

本篇旨在用通俗易懂的语言解释大模型背后的核心技术和概念。

## 📝 内容大纲

*   **核心概念**: Transformer, Attention, Token 解释。
*   **[量化与蒸馏 (Quantization & Distillation)](quantization.md)**: 如何让大模型变小、变快。
*   **模型架构**: MoE (混合专家), Encoder-Decoder vs Decoder-only.

## 🧠 关键术语速查

*   **Token (词元)**: 模型处理文本的最小单位，不是单词，通常 1000 tokens ≈ 750 英文单词。
*   **Parameters (参数量)**: 衡量模型“脑容量”的指标，如 7B (70亿), 70B。通常参数越多，智能越高，计算量越大。
*   **Context Window (上下文窗口)**: 模型一次能“记住”的文本长度。
*   **Quantization (量化)**: 降低模型精度 (如 FP16 -> INT4) 以减少显存占用，通常对智能影响较小。
*   **Temperature (温度)**: 控制输出的随机性。温度越高，回答越有创意；温度越低，回答越严谨。
