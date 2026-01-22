# LLM Starter Guide

[English](./README.md) | [中文](./README_zh.md) | [日本語](./README_ja.md)

Welcome to the **LLM Starter Guide** (formerly ollama-models)! This GitHub Repository is designed for newcomers to quickly understand, install, using, and deploying popular open-source Large Language Models (LLMs).

This project is divided into several sections, ranging from basic tool usage to advanced training and deployment, aiming to be a one-stop reference manual for your AI journey.

## 📚 Table of Contents

### 📐 Section 1: Fundamentals
*   **[The Transformer Architecture](docs/en/technology/architecture/transformer.md)**
    *   Encoder vs Decoder, Self-Attention Mechanism (Mathematical derivation), Mermaid architecture diagrams.
*   **[Tokens & Embeddings](docs/en/technology/architecture/tokens_embeddings.md)**
    *   Tokenization principles (BPE), Vector Space explanation.
*   **[Generation Strategies](docs/en/technology/inference/generation.md)**
    *   Sampling (Temperature, Top-P, Min-P), Beam Search details.

### 🛠️ Section 2: Engineering
*   **[Hardware & VRAM](docs/en/deployment/hardware.md)**
    *   VRAM calculation formulas, Memory Bandwidth bottlenecks, Quantization principles.
*   **[Prompt Engineering for Developers](docs/en/deployment/prompt_engineering.md)**
    *   CoT (Chain of Thought), ReAct (Agent), Structured Outputs (JSON).
*   **[RAG Systems Internals](docs/en/technology/rag.md)**
    *   Vector DB Indexing, Hybrid Search, System Architecture.

### 🏛️ Section 3: Models
*   **[Model Architectures](docs/en/models/architecture.md)**
    *   Llama (SwiGLU, RMSNorm) vs Mistral (Sliding Window) vs MoE.
*   **[Benchmarks Deconstructed](docs/en/technology/benchmarks.md)**
    *   MMLU, GSM8K, Chatbot Arena (Elo) deep dive.
*   **[Ollama Model List](docs/en/models/ollama/model_list.md)** & **[Hugging Face List](docs/en/models/huggingface/model_list.md)**

### ⚗️ Section 4: Training
*   **[Instruction Tuning & Templates](docs/en/training/chat_templates.md)**
    *   ChatML vs Alpaca, Special Tokens, Training formats.
*   **[Data Engineering](docs/en/training/data_engineering.md)**
    *   Cleaning pipelines, Deduplication (MinHash), Synthetic Data.
*   **[Training Pipeline](docs/en/training/pipeline.md)** & **[Fine-tuning Techniques](docs/en/training/fine_tuning.md)**

### ⚙️ Section 5: Ecosystem
*   **[Ollama Advanced](docs/en/models/ollama/advanced_config.md)**
    *   Concurrency, GPU Offloading logic, Custom Modelfiles.
*   **[Hugging Face Advanced](docs/en/models/huggingface/advanced_usage.md)**
    *   `bitsandbytes` low-level quant, `accelerate` device map, FlashAttention-2.
*   **[Agent Skills & Patterns](docs/en/deployment/agent_skills.md)**
    *   The Loop: Researcher (RAG), Coder (REPL), Analyst (Data). Mermaid diagrams included.

---

## 💻 Quick Start

If you are new here, we recommend reading the **[Ollama Guide](docs/en/models/ollama/README.md)** first. You can start chatting on your computer with just one command!

```bash
ollama run llama3
```

## 🤝 Contribution
Contributions via Issues or Pull Requests to enrich the model list or correct content are welcome.

## 📞 Support

- 📧 Email: chenrukun80s@gmail.com
- 🐛 Issues: [GitHub Issues](https://github.com/terry80s/ollama-models/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/terry80s/ollama-models/discussions)

---

⭐ If this repository helps you, please give it a star on GitHub!
