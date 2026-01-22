# Hugging Face 篇

Hugging Face 是 AI 领域的 "GitHub"，汇集了海量的预训练模型、数据集和 Demo。对于开发者来说，学会使用 Hugging Face 的生态系统（特别是 `transformers` 库）是必修课。

## 📝 内容大纲 (Content)

*   **[基础使用 (Basic Usage)](basic_usage.md)**: `huggingface-cli` 命令行与 Python 代码调用示例。
*   **[模型列表 (Model List)](model_list.md)**: 热门 Hugging Face 模型介绍 (Base, Instruct, GGUF 等)。

## 📦 核心库

*   `transformers`: 加载和运行模型的核心库。
*   `huggingface_hub`: 用于下载模型和管理仓库。
*   `peft`: 用于参数高效微调 (LoRA 等)。
*   `accelerate`: 用于优化模型在 GPU/CPU 上的运行。

## 📥 快速下载模型 (CLI)

安装 CLI 工具：
```bash
pip install -U "huggingface_hub[cli]"
```

下载模型 (示例：Qwen/Qwen2-7B-Instruct)：
```bash
huggingface-cli download Qwen/Qwen2-7B-Instruct
```
