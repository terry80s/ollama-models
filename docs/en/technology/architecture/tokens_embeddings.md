# Tokens & Embeddings: The Language of Machines

Large Language Models do not understand "words" or "letters". They understand numbers (vectors). This chapter explains how text is converted into the mathematical format needed for the Transformer.

## 1. Tokenization

The process of splitting text into smaller units called **Tokens**.

### 1.1 Why not Characters?
*   "a", "p", "p", "l", "e". sequence length = 5.
*   **Pros**: Small vocabulary (26 letters + symbols).
*   **Cons**: Sequences become extremely long. "The quick brown fox..." becomes huge. Attention mechanism scales quadratically $O(n^2)$, so long sequences are computationally expensive.

### 1.2 Why not Words?
*   "apple". sequence length = 1.
*   **Pros**: Efficient sequence length.
*   **Cons**: Massive vocabulary. English has 170,000+ words. Rare words ("Antidisestablishmentarianism") would be "Unknown".

### 1.3 The Solution: Subword Tokenization (BPE)
**Byte-Pair Encoding (BPE)** finds the statistical "sweet spot". It breaks common words into whole tokens, and rare words into sub-parts.

*   `apple` -> `apple` (1 token)
*   `unhappily` -> `un`, `happ`, `ily` (3 tokens)

**Modern Tokenizers**:
*   **Llama 3 Tokenizer**: ~128k Vocabulary size. (Very efficient).
*   **GPT-4 Tokenizer (cl100k)**: ~100k Vocabulary.

> **Rule of Thumb**: 1000 Tokens $\approx$ 750 English Words.

### 1.4 Special Tokens
The model relies on control signals to know when to start or stop.
*   `<|begin_of_text|>` (BOS): Signals the start of a sequence.
*   `<|end_of_text|>` (EOS): Signals the model to stop generating. If the model is "yapping" endlessly, it likely missed predicting this token.
*   `<|pad|>`: Used during batch training to make all sequences the same length.

## 2. Embeddings: The Vector Space

Once tokenized, each token ID (e.g., `apple` = 5023) is converted into a **Vector** (a list of floating-point numbers).

$$
\text{Embedding("King")} = [0.12, -0.45, 0.88, ... 4096 \text{ dims}]
$$

### 2.1 Dimensionality ($d_{model}$)
*   **7B Models**: Typically have a dimension size of 4096.
*   **Meaning**: Each number in the vector represents some abstract semantic feature (e.g., "royalness", "masculinity", "edibility"). We can't interpret them individually, but the model learns them.

### 2.2 Semantic Similarity
In this high-dimensional space, words with similar meanings are geometrically close to each other.

*   $\text{Distance}(\text{"King"}, \text{"Queen"})$ is **small**.
*   $\text{Distance}(\text{"King"}, \text{"Banana"})$ is **large**.

### 2.3 Vector Arithmetic
The famous analogy holds true mathematically:
$$
\text{King} - \text{Man} + \text{Woman} \approx \text{Queen}
$$

### 2.4 Context Window
The **Context Window** (e.g., 8k, 128k) is simply the maximum number of token vectors the model can hold in its attention memory at once.
*   **Exceeding it**: The model forcibly "forgets" the oldest tokens (truncation).

```mermaid
graph TD
    Text["Input Text: 'Hello World'"] --> Tokenizer
    Tokenizer --> Tokens["Tokens: [15496, 2159]"]
    Tokens --> EmbeddingLayer[Embedding Matrix (Vocab x Dim)]
    EmbeddingLayer --> Vectors["Vectors: [[0.1, ...], [0.9, ...]]"]
    Vectors --> Transformer[Transformer Layers]
```
