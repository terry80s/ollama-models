# LLM Starter Guide (LLM 入門ガイド)

[English](./README.md) | [中文](./README_zh.md) | [日本語](./README_ja.md)

**LLM Starter Guide** (旧 ollama-models) へようこそ！これは、現在最も人気のあるオープンソースの大規模言語モデル (LLM) について、初心者でも素早く理解し、インストールして使用できるように設計された GitHub リポジトリです。

このプロジェクトは、基本的なツールの使用方法から高度なトレーニングやデプロイまで、複数のセクションに分かれており、AI の旅におけるワンストップのリファレンスマニュアルになることを目指しています。

## 📚 目次 (Table of Contents)

### 📐 Section 1: Fundamentals (理論基礎)
*   **[The Transformer Architecture](docs/en/technology/architecture/transformer.md)**
    *   Encoder vs Decoder, Self-Attention Mechanism (数学的導出), Mermaid アーキテクチャ図.
*   **[Tokens & Embeddings](docs/en/technology/architecture/tokens_embeddings.md)**
    *   Tokenization の仕組み (BPE), Vector Space の解説.
*   **[Generation Strategies](docs/en/technology/inference/generation.md)**
    *   Sampling (Temperature, Top-P, Min-P), Beam Search の詳細.

### 🛠️ Section 2: Engineering (エンジニアリング実践)
*   **[Hardware & VRAM](docs/en/deployment/hardware.md)**
    *   VRAM 計算式, Memory Bandwidth ボトルネック, Quantization の仕組み.
*   **[Prompt Engineering for Developers](docs/en/deployment/prompt_engineering.md)**
    *   CoT (Chain of Thought), ReAct (Agent), Structured Outputs (JSON).
*   **[RAG Systems Internals](docs/en/technology/rag.md)**
    *   Vector DB Indexing, Hybrid Search, System Architecture.

### 🏛️ Section 3: Models (モデル詳細)
*   **[Model Architectures](docs/en/models/architecture.md)**
    *   Llama (SwiGLU, RMSNorm) vs Mistral (Sliding Window) vs MoE.
*   **[Benchmarks Deconstructed](docs/en/technology/benchmarks.md)**
    *   MMLU, GSM8K, Chatbot Arena (Elo) 詳細解析.
*   **[Ollama Model List](docs/en/models/ollama/model_list.md)** & **[Hugging Face List](docs/en/models/huggingface/model_list.md)**

### ⚗️ Section 4: Training (トレーニング)
*   **[Instruction Tuning & Templates](docs/en/training/chat_templates.md)**
    *   ChatML vs Alpaca, Special Tokens, Training formats.
*   **[Data Engineering](docs/en/training/data_engineering.md)**
    *   Cleaning pipelines, Deduplication (MinHash), Synthetic Data.
*   **[Training Pipeline](docs/en/training/pipeline.md)** & **[Fine-tuning Techniques](docs/en/training/fine_tuning.md)**

### ⚙️ Section 5: Ecosystem (エコシステム)
*   **[Ollama Advanced](docs/en/models/ollama/advanced_config.md)**
    *   Concurrency, GPU Offloading logic, Custom Modelfiles.
*   **[Hugging Face Advanced](docs/en/models/huggingface/advanced_usage.md)**
    *   `bitsandbytes` low-level quant, `accelerate` device map, FlashAttention-2.
*   **[Agent Skills & Patterns](docs/en/deployment/agent_skills.md)**
    *   The Loop: Researcher (RAG), Coder (REPL), Analyst (Data). Mermaid diagrams included.

---

## 💻 本、はじめに (Quick Start)

初めての方は、まず **[Ollama Guide](docs/en/models/ollama/README.md)** を読むことをお勧めします。たった一行のコマンドで、PC 上でチャットを始めることができます！

```bash
ollama run llama3
```

## 🤝 貢献 (Contribution)
モデルリストの充実や内容の修正など、Issue や Pull Request の提出を歓迎します。

## 📞 サポート (Support)

- 📧 Email: chenrukun80s@gmail.com
- 🐛 Issues: [GitHub Issues](https://github.com/terry80s/ollama-models/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/terry80s/ollama-models/discussions)

---

⭐ もしこのリポジトリが役に立ったら、GitHub でスターをお願いします！
