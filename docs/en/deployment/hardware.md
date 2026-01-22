# Hardware & Engineering: The Physics of AI

Running Large Language Models is a systems engineering problem. This chapter breaks down the math behind VRAM, memory bandwidth, and inference latency.

## 1. VRAM: The Hard Constraint

The first question is always: "Will it fit?"

### 1.1 The Formula
$$
\text{VRAM needed} \approx (\text{Parameters} \times \text{Size per Param}) + \text{KV Cache} + \text{Activation Overhead}
$$

**Size per Parameter:**
*   **FP16/BF16**: 2 bytes
*   **INT8**: 1 byte
*   **INT4**: 0.5 bytes (4 bits)

**Example Calculation: Llama 3 8B (INT4)**
$$
8 \times 10^9 \times 0.5 \text{ bytes} = 4 \text{ GB}
$$
*Add ~20% overhead for Context (KV Cache)* $\rightarrow \approx 5.5 - 6 \text{ GB}$.

### 1.2 The KV Cache (Context Memory)
The model needs to store the Key and Value vectors for *every token in the past context*.
$$
\text{KV Cache Size} = 2 \times n_{layers} \times d_{model} \times \text{Context Length} \times \text{Batch Size} \times \text{Bytes}
$$

*   **Impact**: As context grows (e.g., 128k tokens), the KV Cache can become larger than the model weights themselves!
*   **Solution**: **PagedAttention** (used in vLLM) manages this memory like OS virtual memory to prevent fragmentation.

## 2. Memory Bandwidth: The Speed Limit

Speed is rarely limited by Compute (TFLOPS) for single-user inference; it is limited by **Memory Bandwidth**.

$$
\text{Tokens/sec} \approx \frac{\text{Memory Bandwidth (GB/s)}}{\text{Model Size (GB)}}
$$

*   **Example**:
    *   **RTX 4090**: ~1000 GB/s bandwidth.
    *   **Llama 3 70B (INT4)**: 35 GB size.
    *   **Max Theoretical Speed**: $1000 / 35 \approx 28 \text{ tokens/sec}$.

> **Insight**: This is why Apple Silicon (M2/M3 Max) is good for inference. It has unified memory with high bandwidth (up to 400-800 GB/s), rivaling dedicated GPUs.

## 3. Quantization Mechanics

How do we compress "0.12345678" into 4 bits?

### 3.1 GGUF (k-quants)
State-of-the-art quantization for CPU/Mac.
*   **Block-wise**: It doesn't quantize the whole layer uniformly. It splits weights into blocks (e.g., 32 weights).
*   **Scale Factor**: Each block has a small high-precision scale factor (fp16).
*   **Result**: Outlier weights (which are important) don't destroy the precision of regular weights.

### 3.2 GPTQ / AWQ (GPU)
*   **Activation Aware**: It looks at actual data activation to see which weights are "important".
*   **Protection**: It keeps the top 1% most important weights in FP16, quantizing only the rest.

## 4. Multi-GPU Strategies

When one GPU isn't enough.

### 4.1 Pipeline Parallelism (PP)
*   **Method**: Put Layer 1-16 on GPU 1, Layer 17-32 on GPU 2.
*   **Pros**: Simple.
*   **Cons**: Bubble idle time. GPU 2 waits while GPU 1 works.

### 4.2 Tensor Parallelism (TP)
*   **Method**: Split *each matrix* across GPUs.
    *   $A \times B$: Split $A$ into $[A_1, A_2]$ and multiply in parallel.
*   **Pros**: Lowest latency.
*   **Cons**: Requires extremely fast interconnect (NVLink). Hard to do over Ethernet.

```mermaid
graph LR
    subgraph Single GPU
    Layer1 --> Layer2 --> Layer3
    end
    subgraph Pipeline Parallelism
    G1[GPU 1: Layers 1-2] -->|Transfer P2P| G2[GPU 2: Layers 3-4]
    end
    subgraph Tensor Parallelism
    Input --> Split{Split}
    Split --> G1_Part[GPU 1: Part A]
    Split --> G2_Part[GPU 2: Part B]
    G1_Part --> AllReduce[AllReduce Sync]
    G2_Part --> AllReduce
    AllReduce --> Output
    end
```
