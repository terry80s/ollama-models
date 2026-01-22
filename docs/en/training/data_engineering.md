# Data Engineering: The Oxygen of AI

"It's not the model, it's the data." This chapter covers the unglamorous but critical work of cleaning and preparing data.

## 1. The Pipeline: Garbage Collection

Raw internet data (Common Crawl) is 90% garbage (SEO spam, porn, error logs).

### 1.1 Heuristic Filtering
Simple rules to discard bad data:
*   **Perplexity Filter**: If a sentence has extremely high perplexity (random characters), drop it.
*   **Length Filter**: Documents < 50 words are usually low quality.
*   **Language ID**: Use `fastText` to ensure only the target language is kept.
*   **Symbol Ratio**: If `{` `}` `\` `(` appear > 10% of characters -> likely code/latex, not prose.

### 1.2 Deduplication (The Secret Sauce)
Training on the same document twice causes the model to memorize instead of generalize.
*   **Exact Dedup**: Hash the file (SHA256). Easy.
*   **Fuzzy Dedup (MinHashLSH)**: Detect documents that are 95% similar (e.g., SEO spam with just changed nouns).
    *   *Effect*: Llama 1's performance boost came largely from better dedup than GPT-3.

### 1.3 PII Removal
Privacy is critical. You must scrub:
*   Email addresses (Regex).
*   Phone numbers.
*   Social Security Numbers.

## 2. Synthetic Data
We are running out of high-quality human text. The future is **Synthetic Data** — using a smart model (GPT-4) to teach a dumb model (Llama 8B).

*   **Self-Instruct**: Ask GPT-4 to generate examples of complex tasks.
*   **Evol-Instruct**: Ask GPT-4 to iterate on a question to make it harder/more complex. "Rewrite this Python problem to include error handling and async."
*   **Textbook Quality**: Microsoft's Phi models were trained on "textbook-like" synthetic data, proving quality > quantity.

```mermaid
graph LR
    Raw[Raw Crawl] --> Heuristics[Heuristic Filter]
    Heuristics --> Dedup[MinHash Dedup]
    Dedup --> PII[PII Scrubbing]
    PII --> Tokenize[Tokenization]
    Tokenize --> Train[Training Ready]
```
