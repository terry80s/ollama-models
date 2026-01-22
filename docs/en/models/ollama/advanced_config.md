# Ollama Advanced: Production Engineering

Moving beyond `ollama run`. How to tune the engine for production.

## 1. Environment Variables

Ollama is configured via environment variables.

| Variable | Default | Function |
| :--- | :--- | :--- |
| `OLLAMA_HOST` | `127.0.0.1:11434` | Bind address. Set to `0.0.0.0` to expose to LAN. |
| `OLLAMA_KEEP_ALIVE` | `5m` | How long to keep model in VRAM after request. Set `-1` to keep forever. |
| `OLLAMA_NUM_PARALLEL`| `1` | **Concurrency**. How many simultaneous requests to handle. Requires more VRAM. |
| `OLLAMA_MAX_LOADED_MODELS` | `1` | How many *different* models to hold in VRAM. |

## 2. Concurrency & Throughput

By default, Ollama queues requests. To serve 4 users instantly:
1.  Set `OLLAMA_NUM_PARALLEL=4`.
2.  **Implication**: The KV Cache size multiplies by 4.
    $$ \text{VRAM} = \text{Model Weights} + (4 \times \text{Context Usage}) $$

## 3. GPU Offloading Logic
Ollama automatically splits the model between GPU (VRAM) and CPU (RAM) if VRAM is insufficient.
*   **The Bottleneck**: The layer at the "cut point" requires copying data over PCIe bus. This drastically slows down inference (e.g., from 50 t/s -> 5 t/s).
*   **Tip**: Always aim to fit 100% layers on GPU. It's better to use a smaller quantized model (Q4_K_M) that fits fully than a larger one (Q8) that offloads.

## 4. Modelfile `TEMPLATE`
You can hardcode the chat template into the Modelfile.

```dockerfile
FROM llama3
# Go syntax template
TEMPLATE """{{ if .System }}<|start_header_id|>system<|end_header_id|>

{{ .System }}<|eot_id|>{{ end }}{{ if .Prompt }}<|start_header_id|>user<|end_header_id|>

{{ .Prompt }}<|eot_id|>{{ end }}<|start_header_id|>assistant<|end_header_id|>

{{ .Response }}<|eot_id|>"""
```
