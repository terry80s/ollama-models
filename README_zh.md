# LLM Starter Guide (LLM 入门指南)

[English](./README.md) | [中文](./README_zh.md) | [日本語](./README_ja.md)

欢迎来到 **LLM Starter Guide** (原 ollama-models)！这是一个专为新人设计的 GitHub Repository，旨在帮助大家快速了解、安装和使用当前最流行的开源大语言模型 (LLM)。

本项目分为多个板块，从基础的工具使用到进阶的训练和部署，希望能成为你 AI 之旅的一站式参考手册。

## 📚 目录 (Table of Contents)

### 📐 Section 1: Fundamentals (理论基础)
*   **[The Transformer Architecture](docs/en/technology/architecture/transformer.md)**
    *   Encoder vs Decoder, Self-Attention Mechanism (数学推导), Mermaid 架构图.
*   **[Tokens & Embeddings](docs/en/technology/architecture/tokens_embeddings.md)**
    *   Tokenization 原理 (BPE), Vector Space 解释.
*   **[Generation Strategies](docs/en/technology/inference/generation.md)**
    *   Sampling (Temperature, Top-P, Min-P), Beam Search 详解.

### 🛠️ Section 2: Engineering (工程实践)
*   **[Hardware & VRAM](docs/en/deployment/hardware.md)**
    *   显存计算公式, Memory Bandwidth 瓶颈, Quantization 原理.
*   **[Prompt Engineering for Developers](docs/en/deployment/prompt_engineering.md)**
    *   CoT (思维链), ReAct (Agent), Structured Outputs (JSON).
*   **[RAG Systems Internals](docs/en/technology/rag.md)**
    *   Vector DB Indexing, Hybrid Search, System Architecture.

### 🏛️ Section 3: Models (模型详解)
*   **[Model Architectures](docs/en/models/architecture.md)**
    *   Llama (SwiGLU, RMSNorm) vs Mistral (Sliding Window) vs MoE.
*   **[Benchmarks Deconstructed](docs/en/technology/benchmarks.md)**
    *   MMLU, GSM8K, Chatbot Arena (Elo) 深度解析.
*   **[Ollama 模型列表](docs/en/models/ollama/model_list.md)** & **[Hugging Face 列表](docs/en/models/huggingface/model_list.md)**

### ⚗️ Section 4: Training (训练炼丹)
*   **[Instruction Tuning & Templates](docs/en/training/chat_templates.md)**
    *   ChatML vs Alpaca, Special Tokens, Training formats.
*   **[Data Engineering](docs/en/training/data_engineering.md)**
    *   Cleaning pipelines, Deduplication (MinHash), Synthetic Data.
*   **[Training Pipeline](docs/en/training/pipeline.md)** & **[Fine-tuning Techniques](docs/en/training/fine_tuning.md)**

### ⚙️ Section 5: Ecosystem (工具进阶)
*   **[Ollama Advanced](docs/en/models/ollama/advanced_config.md)**
    *   Concurrency, GPU Offloading logic, Custom Modelfiles.
*   **[Hugging Face Advanced](docs/en/models/huggingface/advanced_usage.md)**
    *   `bitsandbytes` low-level quant, `accelerate` device map, FlashAttention-2.
*   **[Agent Skills & Patterns](docs/en/deployment/agent_skills.md)**
    *   The Loop: Researcher (RAG), Coder (REPL), Analyst (Data). Mermaid diagrams included.

---

## 💻 快速开始

如果你是第一次接触，建议先阅读 **[Ollama 篇](docs/en/models/ollama/README.md)**，只需一行命令即可在你的电脑上聊天！

```bash
ollama run llama3
```

## 🤝 贡献
欢迎提交 Issue 或 Pull Request 来丰富模型列表或修正内容。

## 📞 支持 (Support)

- �� Email: chenrukun80s@gmail.com
- 🐛 Issues: [GitHub Issues](https://github.com/terry80s/ollama-models/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/terry80s/ollama-models/discussions)

---

⭐ 如果这个仓库对你有帮助，请在 GitHub 上点一颗星！
