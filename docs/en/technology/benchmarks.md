# Benchmarks Deconstructed: Measuring Intelligence

"My model beats GPT-4!" — Every standardized benchmark chart ever. Here is what they actually measure.

## 1. MMLU (Massive Multitask Language Understanding)
*   **Format**: 57 subjects, multiple choice (A, B, C, D).
*   **Scope**: STEM, Humanities, Social Sciences.
*   **What it measures**: **World Knowledge**. Did the model memorize Wikipedia and textbooks?
*   **Flaw**: Easy to "game" or contaminate training data.

## 2. GSM8K (Grade School Math 8K)
*   **Format**: Grade school math word problems.
*   **Scope**: Multi-step arithmetic and logic.
*   **What it measures**: **Reasoning Chain**. Can the model hold variables in memory over 3-4 steps without losing track?

## 3. HumanEval / MBPP
*   **Format**: Complete the Python function.
    ```python
    def fibonacci(n):
        # Your code here
    ```
*   **What it measures**: **Coding Ability**.
*   **Flaw**: Models might have seen these exact LeetCode problems in GitHub training data.

## 4. IFEval (Instruction Following Evaluation)
*   **Format**: Complex constraints. "Write a story about a cat, more than 400 words, no use of the letter 'e', JSON format."
*   **What it measures**: **Control**. Can the model follow strict negative constraints?

## 5. LMSYS Chatbot Arena (The Gold Standard)
*   **Format**: Blind A/B testing with humans. You ask a question, Model A and Model B answer anonymously. You vote.
*   **Metric**: **Elo Rating** (Chess ranking system).
*   **Why it matters**: It captures "Vibes" — formatting, tone, helpfulness — which static benchmarks miss.

> **Goodhart's Law**: "When a measure becomes a target, it ceases to be a good measure."
> Because benchmarks are public, many open models are unintentionally (or intentionally) trained on the test questions. **Trust the Arena (Elo) more than the paper.**
