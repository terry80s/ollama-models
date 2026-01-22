# Ollama 推荐模型列表

以下是目前社区中最热门、最适合本地运行的开源大模型。建议根据你的电脑配置选择下载。

> [!NOTE]
> **下载量** 数据参考自 Hugging Face 和 Ollama 社区的估算 (截至 2025-01)。
> 关于 **8B**, **Quantization** 等术语的含义，请参考 **[术语集 (Glossary)](../../glossary.md)**。
> **最低配置** 为流畅运行推理 (Inference) 所需的估算值。

---

## 🦙 Llama 3.1 8B
Meta (Facebook) 发布的最新一代最强开源小模型，综合能力超越了许多更大参数的模型。

| 属性 | 详细信息 |
| :--- | :--- |
| **模型名字** | `llama3.1:8b` |
| **发布日期** | 2024-07-23 |
| **下载量** | 350M+ (全系列) |
| **链接** | [Ollama Library](https://ollama.com/library/llama3.1) |
| **大小** | 4.7 GB (Q4_0 量化版) |
| **类型** | Base / Instruct (指令微调) |
| **应用方向** | 通用对话、逻辑推理、工具调用、多语言翻译 |
| **最低配置** | **RAM**: 8GB (CPU) / **VRAM**: 6GB (GPU) |
| **概要** | 目前 8B 量级下的“版本之子”。支持 128k 上下文窗口，逻辑推理能力大幅提升，是本地部署的首选模型。 |

```bash
ollama run llama3.1
```

---

## 💎 Gemma 2 9B
Google DeepMind 发布的开放权重模型，基于 Gemini 同源技术架构。

| 属性 | 详细信息 |
| :--- | :--- |
| **模型名字** | `gemma2:9b` |
| **发布日期** | 2024-06-27 |
| **下载量** | 500k+ |
| **链接** | [Ollama Library](https://ollama.com/library/gemma2) |
| **大小** | 5.5 GB (Q4_0 量化版) |
| **类型** | Instruct |
| **应用方向** | 创意写作、知识问答、数学推理 |
| **最低配置** | **RAM**: 12GB (CPU) / **VRAM**: 8GB (GPU) |
| **概要** | 9B 参数却有着惊人的性能，在许多基准测试中超越了 Llama 3 8B。尤其擅长知识类问答和逻辑推理，但回复风格较为严谨。 |

```bash
ollama run gemma2
```

---

## 🌪️ Mistral 7B v0.3
法国 Mistral AI 团队的成名作最新版，以“小而美”著称。

| 属性 | 详细信息 |
| :--- | :--- |
| **模型名字** | `mistral:7b` (v0.3) |
| **发布日期** | 2024-05-22 |
| **下载量** | 10M+ (系列累计) |
| **链接** | [Ollama Library](https://ollama.com/library/mistral) |
| **大小** | 4.1 GB (Q4_0 量化版) |
| **类型** | Instruct |
| **应用方向** | 快速对话、RAG (检索增强生成)、代码片段 |
| **最低配置** | **RAM**: 8GB (CPU) / **VRAM**: 6GB (GPU) |
| **概要** | 性能与速度的完美平衡。v0.3 版本增加了 Function Calling 支持，非常适合集成到应用程序中作为 Agent 大脑。 |

```bash
ollama run mistral
```

---

## 🔬 Phi-3 Mini (3.8B)
Microsoft 发布的“手机级”小模型，训练数据极为精炼。

| 属性 | 详细信息 |
| :--- | :--- |
| **模型名字** | `phi3:3.8b` |
| **发布日期** | 2024-04-23 |
| **下载量** | Unknown |
| **链接** | [Ollama Library](https://ollama.com/library/phi3) |
| **大小** | 2.3 GB (Q4_0 量化版) |
| **类型** | Instruct (128k Context) |
| **应用方向** | 移动端部署、简单逻辑推理、摘要生成 |
| **最低配置** | **RAM**: 4GB (CPU) / **VRAM**: 3GB (GPU) |
| **概要** | 极小的体积（2.3GB），可以在老旧笔记本甚至手机上流畅运行。虽然知识储备不如大模型，但逻辑推理能力惊人地强。 |

```bash
ollama run phi3
```

---

# 💻 代码编程 (Coding Models)
专为写代码、Debug、解释代码训练的模型。

## 🧞‍♂️ DeepSeek Coder V2
目前开源界最强的代码模型，支持 300+ 种编程语言。

| 属性 | 详细信息 |
| :--- | :--- |
| **模型名字** | `deepseek-coder-v2` |
| **发布日期** | 2024-06 |
| **下载量** | 1.3M+ |
| **链接** | [Ollama Library](https://ollama.com/library/deepseek-coder-v2) |
| **大小** | 8.9 GB (Lite版 Q4_0) |
| **类型** | MoE (16B Total / 2.4B Active) |
| **应用方向** | 代码补全、Bug修复、LeetCode解题 |
| **最低配置** | **RAM**: 16GB (CPU) / **VRAM**: 12GB (GPU) |
| **概要** | 采用混合专家 (MoE) 架构，以极小的推理成本达到了 GPT-4 级别的代码能力。Lite 版本适合在 MacBook Pro 上运行。 |

```bash
ollama run deepseek-coder-v2
```

---

# 👁️ 多模态视觉 (Vision / LMMs)
这模型不仅“能读”，还能“能看”。发一张图给它，它能回答关于图片的问题。

## 🌋 LLaVA v1.6 (Large Language-and-Vision Assistant)
最经典的开源视觉大模型。

| 属性 | 详细信息 |
| :--- | :--- |
| **模型名字** | `llava:v1.6` |
| **发布日期** | 2024-01-30 |
| **下载量** | 5M+ |
| **链接** | [Ollama Library](https://ollama.com/library/llava) |
| **大小** | 4.7 GB (7B版) |
| **类型** | Vision-Language (Based on Vicuna/Mistral) |
| **应用方向** | 图片描述、OCR (文字提取)、甚至解释 Meme 图 |
| **最低配置** | **RAM**: 8GB |
| **概要** | v1.6 版本支持了动态分辨率 (高达 672x672)，极大地提升了 OCR 和细节识别能力。 |

```bash
ollama run llava:v1.6
```

## 🌙 Moondream 2
可以在手机树莓派上跑的超轻量视觉模型。

| 属性 | 详细信息 |
| :--- | :--- |
| **模型名字** | `moondream` |
| **发布日期** | 2024-03 |
| **下载量** | 1M+ |
| **链接** | [Ollama Library](https://ollama.com/library/moondream) |
| **大小** | 1.7 GB |
| **类型** | Small VLM (1.6B) |
| **应用方向** | 边缘设备部署、摄像头实时分析 |
| **最低配置** | **RAM**: 4GB |
| **概要** | 只有 1.6B 参数，速度飞快。虽然不擅长复杂的哲学讨论，但“看图说话”的基础能力非常扎实。 |

```bash
ollama run moondream
```

---

# 🏢 企业级巨舰 (Large Scale)
如果你有高端显卡 (RTX 3090/4090 x2) 或者 MacBook Max，这些大家伙是你的目标。

## 🇨🇳 Qwen 2.5 72B (通义千问)
目前开源领域 (100B以内) 的绝对王者。

| 属性 | 详细信息 |
| :--- | :--- |
| **模型名字** | `qwen2.5:72b` |
| **发布日期** | 2024-09 |
| **下载量** | 极高 |
| **链接** | [Ollama Library](https://ollama.com/library/qwen2.5) |
| **大小** | 41 GB (Q4_0 量化版) |
| **类型** | Dense (72B) |
| **应用方向** | 复杂逻辑推理、长篇创意写作、多语言翻译 |
| **最低配置** | **RAM**: 64GB (Mac Unified) / **VRAM**: 48GB (Dual 3090/4090) |
| **概要** | 72B 的参数量带来了质的飞跃。它的指令遵循能力和逻辑推理能力完全可以替代 GPT-4 用于生产环境。 |

```bash
ollama run qwen2.5:72b
```

## ⌘ Command R+
专为 RAG (检索增强生成) 和工具调用优化的模型。

| 属性 | 详细信息 |
| :--- | :--- |
| **模型名字** | `command-r-plus` |
| **发布日期** | 2024-08 |
| **下载量** | High |
| **链接** | [Ollama Library](https://ollama.com/library/command-r-plus) |
| **大小** | 58 GB (Q4_0 量化版) |
| **类型** | 104B Parameters |
| **应用方向** | 企业知识库问答 (RAG)、Agent Tool Use |
| **最低配置** | **RAM**: 96GB (Mac M2/M3 Max) / **VRAM**: 64GB+ |
| **概要** | 自带 128k 上下文，极其擅长根据提供的文档回答问题（不易幻觉）。它是目前最适合做企业级 Search Bot 的开源模型。 |

```bash
ollama run command-r-plus
```
```bash
ollama run command-r-plus
```

---

# 🇨🇳 国产之光 (Chinese Powerhouses)
中文能力经过特别优化，更懂中国文化和语境的模型。

## 🟦 GLM-4-9B (ChatGLM Next Gen)
清华大学与智谱 AI 的最新力作，单卡可跑的最强中文模型之一。

| 属性 | 详细信息 |
| :--- | :--- |
| **模型名字** | `glm4:9b` |
| **发布日期** | 2024-06 |
| **下载量** | High |
| **链接** | [Ollama Library](https://ollama.com/library/glm4) |
| **大小** | 5.5 GB (Q4_0) |
| **类型** | Dense (9B) |
| **应用方向** | 中文创意写作、古文理解、超长文本摘要 |
| **最低配置** | **RAM**: 12GB+ |
| **概要** | 9B 的尺寸却有惊人的性能。它支持 128k 上下文（甚至有 1M 版本），在长文本和复杂指令遵循上表现极其出色。 |

```bash
ollama run glm4
```

## 0️⃣ Yi-1.5 34B
李开复老师创办的 01.AI (零一万物) 出品的优质中型模型。

| 属性 | 详细信息 |
| :--- | :--- |
| **模型名字** | `yi:34b` |
| **发布日期** | 2024-05 |
| **下载量** | Medium |
| **链接** | [Ollama Library](https://ollama.com/library/yi) |
| **大小** | 20 GB (Q4_0) |
| **类型** | Dense (34B) |
| **应用方向** | 高质量内容生成、逻辑推理 |
| **最低配置** | **RAM**: 32GB+ |
| **概要** | 34B 是一个“黄金尺寸”，比 7B 聪明得多，又比 72B 容易跑。Yi 系列以高质量预训练数据著称。 |

```bash
ollama run yi:34b
```

---

# 🌌 前沿探索 (Frontier Open Weights)
开源界的最强战力，通常需要服务器级硬件。

## 🐳 DeepSeek V3
目前 (2025) 开源界的最强模型，性能匹敌 GPT-4o / Claude 3.5 Sonnet。

| 属性 | 详细信息 |
| :--- | :--- |
| **模型名字** | `deepseek-v3` |
| **发布日期** | 2024-12 |
| **大小** | ~380 GB (Full) / 不适合 Ollama 直接跑 |
| **类型** | MoE (671B Total / 37B Active) |
| **概要** | 由于体积过大 (671B)，通常很难在本地完整运行。Ollama 社区通常提供蒸馏版或量化版。建议使用 API 或在 8xH100 集群上部署。**注意：DeepSeek Coder V2 是其代码特化版，更适合本地运行。** |

## ✖️ Grok-1
Elon Musk (xAI) 开源的巨型 MoE 模型。

| 属性 | 详细信息 |
| :--- | :--- |
| **模型名字** | `grok` (Not usually on Ollama Hub) |
| **发布日期** | 2024-03 |
| **大小** | 296 GB |
| **类型** | MoE (314B Parameters) |
| **概要** | 开源精神的图腾 ("Open weights is not enough, open the whole thing")。由于参数量巨大（314B），主要用于研究，极少用于个人本地推理。 |
