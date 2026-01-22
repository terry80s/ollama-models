# Model Architectures: Under the Hood

While most modern LLMs are Transformers, the devil is in the details (and the layer norm).

## 1. The Standard: Llama Architecture

Meta's Llama series set the standard for open weights.
*   **Normalization**: **RMSNorm** (Root Mean Square Normalization). Unlike LayerNorm, it doesn't re-center the mean, only scales directly. It's faster.
*   **Activation Function**: **SwiGLU** (Swish Gated Linear Unit). A gated mechanism that allows better gradient flow than ReLU/GELU.
    $$ \text{SwiGLU}(x) = \text{Swish}(xW) \otimes (xV) $$
*   **Positional Embedding**: **RoPE** (Rotary Positional Embeddings).

## 2. Mistral & Sliding Window

Mistral 7B introduced optimization for long contexts (before RoPE scaling became standard).

*   **Sliding Window Attention (SWA)**:
    *   Instead of attending to *all* past tokens (Quadratic cost), each token only attends to the last 4096 tokens.
    *   **The Trick**: Information propagates through layers. Token $t_{10000}$ can affect $t_{10002}$ indirectly even if window is small, because $t_{10000}$ influenced $t_{9000}$ at Layer 1, which influenced $t_{10000}$ at Layer 2.

## 3. Mixture of Experts (MoE) - Mixtral

How do you get GPT-4 level intelligence without GPT-4 level inference cost?

**Sparse MoE**:
*   **Experts**: The FeedForward Network (FFN) layer is split into $N$ smaller networks (Experts).
*   **Router (Gate)**: For every token, a small neural net decides *which* 2 experts are best suited to process it.
*   **The Math**:
    $$ y = \sum_{i \in TopK} g_i(x) E_i(x) $$
    where $g(x)$ is the gate probability and $E_i(x)$ is the expert output.

**Mixtral 8x7B Stats**:
*   **Total Parameters**: 47B.
*   **Active Parameters**: ~13B (per token).
*   **Result**: 47B level knowledge with 13B level inference speed.

## 4. Architecture Comparison

| Feature | Llama 3 | Mistral 7B | Mixtral 8x7B |
| :--- | :--- | :--- | :--- |
| **Attention** | GQA (Grouped Query) | Sliding Window + GQA | GQA |
| **FFN Layer** | Dense SwiGLU | Dense SwiGLU | MoE (8 Experts, Top-2) |
| **Pos Emb** | RoPE (base 500k) | RoPE | RoPE |
| **Context** | 128k | 32k | 32k |

```mermaid
classDiagram
    class TransformerLayer {
        +Attention()
        +FeedForward()
    }
    class DenseFFN {
        +UpProj
        +GateProj
        +DownProj
    }
    class MoEFFN {
        +Router()
        +Expert1
        +Expert2
        +Expert...N
    }
    TransformerLayer <|-- DenseFFN : Llama/Mistral
    TransformerLayer <|-- MoEFFN : Mixtral/Grok
```
