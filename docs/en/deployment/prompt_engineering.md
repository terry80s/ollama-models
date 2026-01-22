# Prompt Engineering for Developers

Forget "magic words". Prompt Engineering is **programming in natural language**. It is about influencing the latent space activation to steer the generation trajectory.

## 1. The Basics: Context Steering

The model is a completion engine. It wants to continue the pattern.

*   **Zero-shot**: "Translate to French: Hello."
*   **Few-shot (In-Context Learning)**: Providing examples to set the pattern.
    ```text
    English: Good morning -> French: Bonjour
    English: Good night -> French: Bonne nuit
    English: Hello -> French:
    ```
    *   **Why it works**: The examples move the model's internal state to a "Translation Subspace".

## 2. Chain of Thought (CoT)

LLMs are bad at math and logic if forced to answer immediately. They need "thinking time" (tokens) to compute intermediate steps.

*   **Standard**: "Q: If I have 3 apples and eat 1, then buy 2, how many? A: 4." (Often fails on complex logic).
*   **CoT**: "Let's think step by step. 1. Start with 3. 2. Eat 1 -> 2 left. 3. Buy 2 -> 2+2=4. Answer: 4."
    *   **Mechanism**: Generating the reasoning tokens allows the Attention mechanism to attend to those intermediate numbers for the final calculation.

## 3. ReAct: usage of Tools (Agents)

**ReAct = Reasoning + Acting**. This is how Agents work.

The loop:
1.  **Thought**: The model analyzes the request. "User wants weather in Tokyo."
2.  **Action**: The model outputs a specific keyword. `[CALL_TOOL: weather_api(city="Tokyo")]`
3.  **Observation**: The code executes the API and returns the result to the prompt context. `Observation: 25°C, Sunny`.
4.  **Response**: The model reads the observation and answers. "It is 25°C in Tokyo."

## 4. System Prompts: The Metaprompt

The **System Prompt** (often invisible to end users) sets the boundary conditions.

> "You are a helpful assistant. You must answer in JSON format only. Do not apologize."

*   **Positioning**: Usually inserted as the very first sequence `<|begin_of_text|><|start_header_id|>system<|end_header_id|> ...`.
*   **Attention Bias**: Because it is at the start (index 0), it acts as a global anchor for attention throughout the conversation (though Recency Bias weakens it over time).

## 5. Structured Outputs (JSON Mode)

How to force a creative model to output valid JSON?

1.  **Prompting**: "Output JSON only." (Unreliable).
2.  **Constrained Decoding (Grammar-based)**:
    *   We modify the **Softmax** step.
    *   If we need a key quote `"`, we set the probability of all other tokens (like numbers or letters) to 0.
    *   Tools like `llama.cpp` and `Ollama` support GBNF grammars to enforce this at the logit level.

```mermaid
sequenceDiagram
    participant User
    participant LLM
    participant Tool as WeatherAPI
    
    User->>LLM: "Is it raining in London?"
    LLM->>LLM: Thought: Need real-time info.
    LLM->>Tool: Action: get_weather("London")
    Tool-->>LLM: Observation: {condition: "Rainy", temp: 12}
    LLM->>LLM: Thought: Data received.
    LLM->>User: "Yes, it is currently raining in London."
```
