# 开发框架篇 (Frameworks)

有了模型，如何构建复杂的应用？这就需要开发框架的帮助。

## 🛠️ 为什么要用框架？

大模型的原始 API（如 `generate`）通常只接受一段文本并返回一段文本。但在实际应用中，我们需要：
*   **读取文件**: 让 AI 读取 PDF、Notion、数据库。
*   **记忆上下文**: 记住用户的多轮对话。
*   **工具调用 (Agent)**: 让 AI 搜索网络、操作日历、计算数据。
*   **结构化输出**: 强制 AI 输出 JSON 格式。

框架就是为了解决这些问题而生的“胶水层”。

## 🦜🔗 LangChain

目前最流行的 LLM 应用开发框架，生态极其丰富。

*   **特点**: 组件化设计（Chain, Agent, Memory, Retriever），支持几乎所有的模型和向量数据库。
*   **适用场景**: 通用型应用，特别是有复杂流程（Chain）的任务。
*   **Python 示例**:
    ```python
    from langchain_community.llms import Ollama
    
    llm = Ollama(model="llama3")
    print(llm.invoke("Tell me a join about LangChain"))
    ```

## 🦙 LlamaIndex (GPT Index)

专注于 **RAG (检索增强生成)** 的框架。

*   **特点**: 在数据索引 (Indexing) 和检索 (Retrieval) 方面做得极深。
*   **适用场景**: 构建基于私有知识库的问答系统 (Knowledge Base QA)。
*   **理念**: "Connect custom data to your LLM".

## 📦 其他框架

*   **Dify**: 开源的 LLM 应用开发平台（低代码/无代码），非常适合快速搭建 AI Bot。
*   **AutoGen (Microsoft)**: 多 Agent 协作框架，让多个 AI 角色互相对话来解决问题。
*   **Semantic Kernel (Microsoft)**: 微软推出的轻量级 SDK，更好地集成到传统软件工程中。
