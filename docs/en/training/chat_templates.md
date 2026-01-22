# Instruction Tuning & Chat Templates

The "Chat" interface is an illusion. The model only sees one long string of text. **Chat Templates** are the schema we use to format a conversation into that string.

## 1. The Raw Reality

If you send "Hi", the model receives:
`[System] You are helpful... [User] Hi [Assistant]`

If you mess up the specific delimiters (e.g., use `<|im_start|>` on a Llama model), the model will get confused and output garbage.

## 2. Common Formats

### 2.1 ChatML (OpenAI, Qwen, Yi)
The most robust, XML-like format.
```text
<|im_start|>system
You are a helpful assistant.<|im_end|>
<|im_start|>user
Hello!<|im_end|>
<|im_start|>assistant
```
*   **Pros**: Explicit start/end tokens prevent "Prompt Injection" (User pretending to be System).

### 2.2 Alpaca (Stanford)
Early instruction format, mostly obsolete but seen in old datasets.
```text
### Instruction:
You are a helper.

### Input:
Hello!

### Response:
```

### 2.3 Llama 3 Format
Meta's custom implementation with special reserved token IDs.
```text
<|begin_of_text|><|start_header_id|>system<|end_header_id|>

You are helpful.<|eot_id|><|start_header_id|>user<|end_header_id|>

Hello!<|eot_id|><|start_header_id|>assistant<|end_header_id|>
```

## 3. Why It Matters for Training

When doing **SFT (Supervised Fine-Tuning)**, your data *must* be formatted exactly matching the base model's expected template.

*   **Masking**: In training, we only calculate loss on the *Assistant's* reply, not the User's instruction.
*   **EOS Token**: Crucial. If your training data misses the `<|im_end|>` or `<|eot_id|>` at the end, the model will never stop generating.

```mermaid
graph LR
    JSON[JSON Conversation] --> Template[Jinja2 Template]
    Template --> String[Raw String]
    String --> Tokenizer
    Tokenizer --> IDs[Token IDs]
```
