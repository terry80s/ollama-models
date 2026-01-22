# Hugging Face Advanced: The Power User's Manual

When `pipeline()` isn't enough.

## 1. `bitsandbytes`: 4-bit Loading

To run huge models on consumer cards, we use on-the-fly quantization.

```python
from transformers import AutoModelForCausalLM, BitsAndBytesConfig
import torch

# Configuration object
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",       # NormalFloat4 (optimal distribution)
    bnb_4bit_compute_dtype=torch.float16,
    bnb_4bit_use_double_quant=True,  # Quantize the quantization constants
)

model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Meta-Llama-3-8B",
    quantization_config=bnb_config,
    device_map="auto"
)
```

## 2. `accelerate`: Device Map
`device_map="auto"` is magic, but how does it work?
1.  **Probe**: Checks VRAM on all GPUs and RAM.
2.  **Plan**: Calculates layer sizes.
3.  **Dispatch**:
    *   GPU 0: Embeddings + Layers 1-10
    *   GPU 1: Layers 11-24
    *   CPU: Layers 25-32 (Offload - slow!)

## 3. FlashAttention-2
A kernel-level optimization that makes Transformer attention $O(N)$ memory instead of $O(N^2)$ in practice.
*   **Requirement**: Ampere GPU (RTX 30xx) or newer.
*   **Usage**: `attn_implementation="flash_attention_2"`
*   **Speedup**: 2-3x faster training and inference on long contexts.

## 4. Tokenizer Pitfalls

The most common bug in LLM engineering: **Double BOS**.

```python
# Wrong:
text = "<|begin_of_text|>Hello"
ids = tokenizer(text) 
# Result: [BOS_ID, BOS_ID, Hello_ID]
# The tokenizer adds BOS by default!
```

**Fix**:
```python
tokenizer(text, add_special_tokens=False)
```
