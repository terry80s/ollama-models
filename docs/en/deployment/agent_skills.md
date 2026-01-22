# Agent Skills: Giving LLMs Hands and Eyes

An LLM by itself is a brain in a jar. It can think, but it cannot *do*.
**Agents** are LLMs equipped with **Tools** (Skills) and a **Loop** (Logic) to use them.

## 1. The Core Loop
Instead of a straight line (Input -> Output), an Agent operates in a loop:

1.  **Thought**: "What do I need to solve this?"
2.  **Action**: "I should call `GoogleSearch(query)`."
3.  **Observation**: "The search returned results X, Y, Z."
4.  **Repeat**: "Now I need to read result X."

## 2. Skill: The Researcher (Web RAG)
**Goal**: Answer questions about current events that the model doesn't know.
**Tools**: `SearchEngine`, `WebScraper`.

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant SearchTool
    participant ScraperTool

    User->>Agent: "What is the latest price of NVIDIA?"
    loop Information Gathering
        Agent->>Agent: Thought: I need external info.
        Agent->>SearchTool: Search("NVIDIA stock price today")
        SearchTool-->>Agent: [List of URLs: yahoo.com, google.com...]
        Agent->>ScraperTool: Visit(yahoo.com)
        ScraperTool-->>Agent: "NVDA: $125.40 (+2.5%)"
    end
    Agent->>User: "NVIDIA is trading at $125.40, up 2.5% today."
```

## 3. Skill: The Coder (Self-Healing REPL)
**Goal**: Write code that *actually works*.
**Tools**: `PythonSandbox` (A safe environment to run code).

The key here is **Self-Correction**. If the code fails, the error message is fed back to the LLM.

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant PythonREPL

    User->>Agent: "Calculate the 100th Fibonacci number."
    Agent->>PythonREPL: RunCode(def fib...)
    PythonREPL-->>Agent: Error: RecursionDepthExceeded!
    Agent->>Agent: Thought: Recursive approach failed. I should use iteration.
    Agent->>PythonREPL: RunCode(def fib_iterative...)
    PythonREPL-->>Agent: Result: 354,224,848...
    Agent->>User: "Here is the result: 354,224,848..."
```

## 4. Skill: The Analyst (Data Interpreter)
**Goal**: Analyze raw files and verify insights.
**Tools**: `Pandas`, `Matplotlib`.

1.  **Inspection**: The Agent first runs `df.head()` to understand the data structure.
2.  **Planning**: "I see columns 'Date' and 'Sales'. I should plot a line chart."
3.  **Execution**: Generates Python plotting code.

### Example System Prompt
> You are a Data Analyst. You have access to a python tool.
> 1. ALWAYS print the `df.columns` first.
> 2. When asked to visualize, use `matplotlib` and save to `output.png`.
> 3. Verify your findings with calculating stats (mean, max).

## 5. Implementation (LangChain equivalent)

```python
# Pseudo-code for a ReAct Agent
tools = [GoogleSearch(), PythonREPL()]

def agent_loop(query):
    messages = [SystemMessage("You are a helpful assistant with tools."), UserMessage(query)]
    
    while True:
        response = llm.invoke(messages)
        if response.function_call:
            # Execute tool
            tool_name = response.function_call.name
            result = execute_tool(tool_name)
            # Feed result back
            messages.append(ToolMessage(result))
        else:
            return response.content
```
