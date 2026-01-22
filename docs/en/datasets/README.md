# 训练数据篇 (Datasets)

数据是 AI 的燃料。在大模型的训练过程中，质量高、规模大的数据集至关重要。

## 📝 内容大纲

*   **数据集格式**: 介绍 JSONL, Parquet 等常用训练数据格式。
*   **常用数据集**: 汇总 Hugging Face 上的高质量开源数据集。
*   **下载指南**: 如何高效下载海量数据集。

## 📊 常见数据集类型

1.  **预训练数据 (Pre-training)**:
    *   **Common Crawl**: 互联网网页快照。
    *   **The Pile**: 包含书籍、GitHub 代码、Wiki 等多源数据。
    *   **RedPajama**: Llama 模型训练数据的复刻版。
2.  **指令微调数据 (Instruction Tuning)**:
    *   **Alpaca**: 斯坦福生成的 52k 条指令数据。
    *   **ShareGPT**: 用户与 ChatGPT 的真实对话记录。
    *   **OpenOrca**: 大规模推理增强数据。

## 📥 数据集下载示例

使用 `huggingface-cli` 下载：
```bash
huggingface-cli download --repo-type dataset databricks/databricks-dolly-15k
```
