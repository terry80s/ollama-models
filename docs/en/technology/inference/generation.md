# Generation Strategies: From Probabilities to Poetry

The Transformer outputs a **Probability Distribution** over the entire vocabulary for the *next token*. It does NOT output text directly. How we choose the next token from those probabilities determines if the model is "creative" or "precise".

## 1. The Output: Logits & Softmax

1.  **Logits**: The raw, unnormalized scores from the final layer.
2.  **Softmax**: Converts logits into probabilities (summing to 100%).

$$
P(x_i) = \frac{e^{x_i}}{\sum e^{x_j}}
$$

**Example Output for "The sky is..."**:
*   `blue`: 70%
*   `grey`: 20%
*   `limit`: 5%
*   `potato`: 0.001%

## 2. Greedy Search (Temperature = 0)

*   **Method**: Always pick the token with the highest probability.
*   **Result**: "The sky is blue."
*   **Pros**: Deterministic, reproducible, logical.
*   **Cons**: Repetitive, robotic, can get stuck in loops.
*   **Use Case**: Math, Coding, Classification.

## 3. Sampling (Temperature > 0)

To make text human-like, we select the next token **randomly**, weighted by their probabilities.

### 3.1 Temperature ($T$)
Scales the logits before Softmax.

*   **High $T$ (> 1.0)**: Flattens the distribution. Rare words become more likely.
    *   *Effect*: Creative, unpredictable, potentially hallucinated.
*   **Low $T$ (< 1.0)**: Sharpens the distribution. The top choice becomes even more dominant.
    *   *Effect*: More focused, conservative.

### 3.2 Top-K Sampling
*   **Method**: Only consider the top $K$ most likely tokens. Zero out the rest.
*   **Example ($K=3$)**: Keep `blue`, `grey`, `limit`. Re-normalize and sample.
*   **Goal**: Removes the "long tail" of nonsense words (like `potato`).

### 3.3 Top-P (Nucleus) Sampling
*   **Method**: Keep the smallest set of tokens whose cumulative probability exceeds $P$ (e.g., 0.9).
*   **Why**: Better than Top-K because the number of valid candidates changes dynamically.
    *   "The sky is..." -> Many valid colors (Wide distribution). Top-P keeps many.
    *   "The capital of France is..." -> Only "Paris" (Narrow distribution). Top-P keeps only one.

### 3.4 Min-P
*   **Method**: Discard tokens that are less than $\text{Min-P} \times \text{Prob}(\text{Top Token})$.
*   **Goal**: A modern, more robust alternative relative to the confidence of the best guess.

## 4. Beam Search

Instead of just picking the next token, keep track of the **N best sequences** so far.
*   Explore multiple futures simultaneously.
*   Pick the path that has the highest *total* probability at the end.
*   **Cost**: Computationally expensive (N times slower).
*   **Use Case**: Translation (where grammatical accuracy is paramount).

## 5. The Inference Loop

```mermaid
graph TD
    Start((Start)) --> Context[Input Context]
    Context --> Model
    Model --> Logits[Logits]
    Logits --> Temp[Apply Temperature]
    Temp --> TopP[Apply Top-P filter]
    TopP --> Softmax
    Softmax --> Sample{Sample Next Token}
    Sample --> NewToken[Token: 'blue']
    NewToken --> Append[Append to Context]
    Append --> CheckExit{Is EOS?}
    CheckExit -- No --> Model
    CheckExit -- Yes --> End((Done))
```
