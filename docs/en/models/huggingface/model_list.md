# Hugging Face 推荐模型列表

Hugging Face 上的模型以 Repository ID (仓库ID) 标识。以下是对应 Ollama 推荐列表的原始 Hugging Face 仓库。

> [!TIP]
> 这里的模型通常是未经过量化的 FP16/BF16 版本，体积较大，但精度最高。
> 关于 **FP16**, **GGUF** 等术语，请参考 **[术语集 (Glossary)](../../glossary.md)**。
> 如果你的显存有限，建议寻找后缀带有 `GGUF` 或 `AWQ` 的量化版本仓库。

---

## 🦙 Meta Llama 3.1 8B Instruct
*   **Repository ID**: `meta-llama/Meta-Llama-3.1-8B-Instruct`
*   **链接**: [Model Page](https://huggingface.co/meta-llama/Meta-Llama-3.1-8B-Instruct)
*   **大小**: ~16 GB (FP16)
*   **下载量**: 数百万级
*   **注意**: 这是一个受控模型 (Gated Model)，你需要在 Hugging Face 页面上申请权限并获得批准后，使用 Token 登录才能下载。

---

## 💎 Google Gemma 2 9B Instruct
*   **Repository ID**: `google/gemma-2-9b-it`
*   **链接**: [Model Page](https://huggingface.co/google/gemma-2-9b-it)
*   **大小**: ~18 GB (BF16)
*   **下载量**: 500k+
*   **注意**: 同样需要同意使用协议 (License) 才能下载。

---

## 🌪️ Mistral 7B Instruct v0.3
*   **Repository ID**: `mistralai/Mistral-7B-Instruct-v0.3`
*   **链接**: [Model Page](https://huggingface.co/mistralai/Mistral-7B-Instruct-v0.3)
*   **大小**: ~15 GB (BF16)
*   **下载量**: 极高
*   **特点**: 也可以关注 `mistralai/Mistral-Nemo-12B-Instruct-v1`，这是 Mistral 与 NVIDIA 合作的新模型，性能更强。

---

## 🔬 Microsoft Phi-3 Mini 4K Instruct
*   **Repository ID**: `microsoft/Phi-3-mini-4k-instruct`
*   **链接**: [Model Page](https://huggingface.co/microsoft/Phi-3-mini-4k-instruct)
*   **大小**: ~7.6 GB (FP16)
*   **特点**: 这可能是最容易在 Colab 免费层或者家用 8G 显存 GPU 上跑起来的全精度模型之一。

---

## 🧞‍♂️ DeepSeek Coder V2 Lite
*   **Repository ID**: `deepseek-ai/DeepSeek-Coder-V2-Lite-Instruct`
*   **链接**: [Model Page](https://huggingface.co/deepseek-ai/DeepSeek-Coder-V2-Lite-Instruct)
*   **注意**: 即使是 Lite 版也比普通 7B 模型强很多，尤其是代码方面。

---

## 🌋 LLaVA v1.6 (Vicuna 7B)
*   **Repository ID**: `liuhaotian/llava-v1.6-vicuna-7b`
*   **链接**: [Model Page](https://huggingface.co/liuhaotian/llava-v1.6-vicuna-7b)
*   **注意**: 多模态模型通常需要特殊的 Pipeline 加载，不能只用 `AutoModelForCausalLM`。

---

## 🇨🇳 Qwen 2.5 72B Instruct
*   **Repository ID**: `Qwen/Qwen2.5-72B-Instruct`
*   **链接**: [Model Page](https://huggingface.co/Qwen/Qwen2.5-72B-Instruct)
*   **大小**: ~144 GB (BF16)
*   **注意**: 不要尝试在消费级单卡上运行全精度版本。请寻找 GPTQ-Int4 版本或 GGUF 版本。

---

---

## 🟦 GLM-4-9B Chat
*   **Repository ID**: `THUDM/glm-4-9b-chat`
*   **链接**: [Model Page](https://huggingface.co/THUDM/glm-4-9b-chat)
*   **Context**: Base 128k, Chat-1M version available.
*   **License**: Model Protocol (Commercial needs registration).

---

## 🐳 DeepSeek V3 / V2.5
*   **Repository ID**: `deepseek-ai/DeepSeek-V3`
*   **链接**: [Model Page](https://huggingface.co/deepseek-ai/DeepSeek-V3)
*   **Note**: 671B parameters. Requires massive multi-GPU setup.

---

## 0️⃣ Yi-1.5 34B Chat
*   **Repository ID**: `01-ai/Yi-1.5-34B-Chat`
*   **链接**: [Model Page](https://huggingface.co/01-ai/Yi-1.5-34B-Chat)

