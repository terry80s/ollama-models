# RAG Systems: Giving the Brain a Memory

**Retrieval-Augmented Generation (RAG)** is the architecture for connecting LLMs to private data (PDFs, Company Wikis). It solves the "Knowledge Cutoff" and "Hallucination" problems.

## 1. The Architecture

It connects a **Search Engine** (Retriever) with an **Answer Engine** (LLM).

$$
\text{Generate}(q) = \text{LLM}(\text{Prompt} + \text{Retrieve}(q))
$$

## 2. The Indexing Pipeline (The "Write" Path)

Before we can search, we must prepare the data.

1.  **Loading**: Extract text from PDF, MD, HTML.
2.  **Chunking**: Splitting text into small pieces (e.g., 512 tokens).
    *   *Why?*: If chunks are too big, we waste context window. If too small, we lose semantic meaning.
    *   *Overlap*: We keep 10-20% overlap between chunks to preserve sentences cut in the middle.
3.  **Embedding**: Convert each chunk into a vector (using an Embedding Model like `nomic-embed-text`).
4.  **Upsert**: Store vector + text in a Vector Database (Chroma, Pinecone, Milvus).

## 3. The Retrieval Pipeline (The "Read" Path)

1.  **Query Embedding**: Convert user question "How do I reset password?" into the *same* vector space.
2.  **Vector Search (ANN)**: Find the $K$ chunks with the highest Cosine Similarity.
    *   $\text{Similarity} = \cos(\theta) = \frac{A \cdot B}{||A|| ||B||}$
3.  **Re-ranking (Optional)**: Use a specialized Cross-Encoder model to double-check the top 50 results and pick the best 5. (More accurate, slower).
4.  **Context Injection**: Paste the text of top chunks into the LLM's system prompt.

## 4. Advanced RAG Concepts

### 4.1 Hybrid Search
Vector search is bad at exact keywords (e.g., product SKU "XJ-900").
**Solution**: Combine Vector Search (Semantic) + BM25 (Keyword Search).

### 4.2 Query Transformation
*   **HyDE (Hypothetical Document Embeddings)**: Ask LLM to generate a *fake answer*, then embed that fake answer to find real chunks.
*   **Multi-Query**: Break complex questions into 3 sub-questions and search for all.

```mermaid
graph LR
    subgraph Indexing
    Doc[Document] --> Chunk[Chunking]
    Chunk --> Embed[Embedding Model]
    Embed --> DB[(Vector DB)]
    end
    
    subgraph Retrieval
    User[User Query] --> EmbedQ[Embedding Model]
    EmbedQ --> Search[Vector Search]
    DB --> Search
    Search --> TopK[Top-K Chunks]
    TopK --> Prompt[Construct Prompt]
    Prompt --> LLM[LLM Inference]
    LLM --> Answer
    end
```
