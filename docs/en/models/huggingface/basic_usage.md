# Hugging Face 基础使用指南

[Hugging Face](https://huggingface.co/) 是目前全球最大的 AI 开源社区。使用 Hugging Face 主要通过 Python 的 `transformers` 库进行。

## 📦 环境准备 (Installation)

推荐使用 Python 虚拟环境 (Conda 或 venv)。

1.  **安装 PyTorch** (根据你的硬件选择，参考 [pytorch.org](https://pytorch.org/get-started/locally/))。
2.  **安装 Transformers 及相关库**:
    ```bash
    pip install transformers huggingface_hub accelerate
    ```
    *   `accelerate`: 帮助模型在 GPU/CPU 自动分配，对在大模型上运行至关重要。

3.  **登录 (可选)**:
    如果要下载受限模型 (如 Llama 3)，需要先去 Hugging Face 官网申请 Access Token。
    ```bash
    huggingface-cli login
    # 粘贴你的 Token
    ```

---

## 🐍 Python 代码范例 (Python Examples)

### 1. 使用 Pipeline (最简单)
`pipeline` 是 Hugging Face 提供的极简接口，自动处理了包括预处理、模型推理、后处理的所有步骤。

```python
import torch
from transformers import pipeline

# 自动下载并加载模型 (以 GPT-2 为例，因为它很小)
# device_map="auto" 会自动利用 GPU
pipe = pipeline("text-generation", model="gpt2", device_map="auto")

# 生成文本
result = pipe("Hello, I am a learning AI", max_length=50)
print(result[0]['generated_text'])
```

### 2. 加载模型与分词器 (进阶)
如果你需要更精细的控制，可以分布加载 `Tokenizer` 和 `Model`。

```python
from transformers import AutoTokenizer, AutoModelForCausalLM
import torch

model_id = "microsoft/Phi-3-mini-4k-instruct"

# 1. 加载分词器
tokenizer = AutoTokenizer.from_pretrained(model_id)

# 2. 加载模型
# torch_dtype="auto" 会根据硬件自动选择 float16 或 bfloat16
model = AutoModelForCausalLM.from_pretrained(
    model_id, 
    torch_dtype="auto", 
    device_map="auto", 
    trust_remote_code=True
)

# 3. 准备输入
messages = [
    {"role": "user", "content": "Tell me a joke about Python."},
]
inputs = tokenizer.apply_chat_template(messages, return_tensors="pt", add_generation_prompt=True).to("cuda")

# 4. 推理
outputs = model.generate(inputs, max_new_tokens=50)

# 5. 解码输出
print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

---

## 💾 命令行下载 (CLI Download)

如果你只想下载模型文件（例如给 Ollama 转换用，或者在服务器间传输），可以使用 `huggingface-cli`。

**下载整个仓库：**
```bash
huggingface-cli download meta-llama/Meta-Llama-3.1-8B-Instruct
```

**仅下载特定文件 (如 GGUF):**
```bash
huggingface-cli download Qwen/Qwen2-7B-Instruct-GGUF qwen2-7b-instruct-q4_k_m.gguf --local-dir .
```
